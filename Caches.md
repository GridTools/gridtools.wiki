## K-Caches

A k-Cache is a ring buffer that keeps the vertical neighbors of a grid point
in registers. K-Caches can only be created for temporaries (`tmp_arg`).

A k-Cache is described by its policy (`local`, `fill`, `flush`, `fill_and_flush`,
`bpfill`, `epflush`) and its attached placeholder.

K-Caches *must not* be used with parallel execution policy. All the following
is written with respect to `forward` execution policy, but behaves accordingly
for `backward` execution policy.

### Local policy

Temporaries attached to a k-cache with local policy are completely replaced
by a ring buffer of size `KPlus + KMinus + 1`. Data is only available in the 
multistage where the cache is defined. Other multistages *must not* reuse the
temporary!

The buffer is *uninitialized*, results are *discarded*.

This cache should be used for temporary results that are only relevant during
one multistage. It doesn't make sense to use a non-temporary for this.

Note that a placeholder can only be attached to a k-cache with local policy
if it has a strict vertial access pattern (`extent<0, 0, 0, 0, KMinus, KPlus>`).

### Fill policy

Storages attached to a k-cache with fill policy use a ring buffer to cache
read-accesses from a storage during one multistage. In each k-iteration, the
buffer is filled with the corresponding data from the attached storage.
You *must not* write to the buffers.

This policy cache should be used to cache read accesses with vertical extent.
Say each layer reads data from `tmp(k - 1)` and `tmp(k)`, a k-cache allows us
to cache the read from `tmp(k)` and reuse it in the next iteration as
`tmp(k - 1)`.

Note that you may also access data with horizontal offsets (e.g, `tmp(i - 1)`),
but you must take into account performance degradation. **We could also forbid
this.**

You must take care that the storage attached to the cache is large enough to
serve all "reads" in your code:

```
struct A {
    using out = accessor<0, inout>;
    using tmp = accessor<1, in, extent<0, 0, 0, 0, -4, 4>>;

    // Do-Methods for all but the lowest level
    // ... may also access tmp(k - 4), ...

    // Do-Methods for the lowest interval
    template <typename Eval>
    GT_FUNCTION static void Do(Eval& eval, lowest_level) {
        eval(out()) = eval(tmp(k - 2) + tmp(k + 2));
    }
};
```

If `tmp` is a temporary attached to a k-cache, you must make sure that the accesses
to `tmp(k - 2)` and `tmp(k + 2)` are not out of bounds. Be aware that no diagnostics
are guaranteed for such errors (you may want to disable k-caches to check this).

### Flush policy

Storages attached to a k-cache with flush policy use a ring buffer to avoid
writes to memory during one multistage. The buffer is *uninitialized*, but data
is kept in cache as long as data is within the extent of the storage. Data is
written back and can be reused in the next multistage.

You are not allowed to read or write data with horizontal offsets (you must only
access `tmp(0, 0, koffset)`).

This cache policy should be used to cache write accesses with vertical extent.
Say each layer writes data to `tmp(k)` and reads data from `tmp(k - 1)`, then a
k-cache allows us to keep the write to `tmp(k)` in cache and reuse it in the
next iteration as `tmp(k - 1)`.

You must take care that the storage attached to the cache is large enough to
hold all "reads" and "writes" in your code.

```
struct A {
    using tmp = accessor<0, inout, extent<0, 0, 0, 0, -4, 0>;

    // Do-Methods for all but the lowest level
    // ... may also access tmp(k - 4), ...

    // Do-Methods for the lowest interval
    template <typename Eval>
    GT_FUNCTION static void Do(Eval& eval, highest_level) {
        eval(tmp()) = eval(tmp(k - 2) + tmp(k - 1));
    }
};
```

If `tmp` is a storage attached to a k-cache, you must make sure that the accesses
to `tmp(k - 2)` and `tmp(k - 1)` are not out of bounds for the highest level. Be
aware that no diagnostics are guaranteed for such errors (you may want to disable
k-caches to check this).

### BP fill policy (Begin-Point fill)

The BP fill policy behaves similarly as the fill policy, but the ring buffer is
filled at only one level, which is the lower bound of the first interval in all stages
of the multistage. If this level is out of bounds for the storage attached to the
k-cache, only parts (or even none) of the ring buffer is filled. **weird**

This cache is useful in connection with the EP flush policy, where you write the last
content of your ring buffer into memory, and reload it in the next multistage when
traversing in the opposite direction.

Example: Use EP flush with forward execution policy, and reload using BP fill with
backward execution policy.

*Caution*: In the use case above, you *must* make sure that the extent towards the inner
domain of the EP flush cache is at least as large as the extent towards the inner domain
of the BP fill cache. Let's assume forward execution policy for EP flush and backward
execution policy for BP fill. Let the extent in the forward stage be
`extent<0, 0, 0, 0, -FL, FU>` and in the backward stage be `extent<0, 0, 0, 0, -BL, BU>`.
In this case you must make sure that `FL >= BL`, otherwise the BP fill may not be fed
with enough data. Note that this restriction only holds towards the inner domain; no
restrictions are needed for `FU` and `BU`. **weird**

**Addressing two weird things**: Probably the user should give us
* the fill/flush level (e.g., `KMaximumCenter`): When k-iteration is at `KMaximumCenter`,
  we flush the whole extent (if `extent<0, 0, 0, 0, -2, 2>`, we flush `<KMaximumMinus2,
  KMaximumPlus2>`), or
* the fill/flush interval (e.g., `Interval<KMaximumMinus4, KMaximumPlus2>`): If
  `extent<0, 0, 0, 0, -2, 2>`, we flush `KMaximumMinus4` when k-iteration is at
  `KMaximumMinus2`, we flush `KMaximumMinus3`, when k-iteration is at `KMaximumMinus1`,
  and we flush `<KMaximumMinus2, KMaximumPlus2>` when k-iteration is at `KMaximumCenter`,
  or
* the level where fill/flush starts/ends (e.g., `KMaximumMinus4`): Same outcome as above,
  except that we flush until either the end of storage, or until the end of the k-loop.

Actually, we probably don't even need fill *and* BP fill, because "fill" could be the
default behavior of BP fill.

### EP flush policy (End-Point flush)

The EP flush policy behaves similarly as the flush policy, but the ring buffer is
flushed at only one level, which is the upper bound of the last interval in all stages
of the multistage. If this level is out of bounds for the storage attached to the
k-cache, only parts (or even none) of the ring buffer is flushed **weird**.

A usecase is described in BP fill policy.

**This is weird! Probably the user should give us the level. See above.**

### Fill and flush policy

The fill and flush policy is a combination of the fill policy and the flush policy. The
ring buffer is *initialized* with data from the attached storage and data is written
back when they are written back to the storage. Data can be reused in the next multistage.

You are not allowed to read or write with horizontal offsets (you must only access
`tmp(0, 0, koffset)`.

You must take care that the storage attached to the cache is large enough to
hold all "reads" and "writes" in your code (see flush policy).
