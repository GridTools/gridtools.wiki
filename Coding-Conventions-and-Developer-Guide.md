# Coding Conventions

## metaprograms
* Every type passed as a template argument is checked (asserted). This increase both safety and readability (from trait that checks the type we infer its function)
```C++
template<
    typename MssArray, 
    typename Coords, 
    typename MssLocalDomainArray, 
    enumtype::backend BackendId, 
    enumtype::strategy StrategyId
>
struct mss_functor
{
    BOOST_STATIC_ASSERT((
        is_sequence_of<
            MssLocalDomainArray, 
            is_mss_local_domain
        >::value));
    BOOST_STATIC_ASSERT((
        is_meta_array_of<MssArray, is_mss_descriptor>::value
    ));
    BOOST_STATIC_ASSERT((is_coordinates<Coords>::value));
    ....
}
```
* Avoid "Blob" anti-pattern (see Chapter 2.2 of Book C++ Template Metaprogramming from David Abrahams), 
where one metafunction computes multiple output. It decreases readability. For example in the following example, 
run_functor_traits is a blob anti-pattern
```C++
template<typename run_functor_derived>
class run_functor
{
   typedef typename run_functor_traits<run_functor_derived>::
       execute_policy execute_policy_t;
   typedef typename run_functor_traits<run_functor_derived>::
       arguments arguments_t;
   typedef typename run_functor_traits<run_functor_derived>::
       local_domain local_domain_t;
}
```
Replace it by single output type patterns:
```C++
template<typename run_functor_derived>
class run_functor
{
   typedef typename run_functor_arguments<run_functor_derived>::type 
      arguments_t;
   typedef typename run_functor_local_domain<run_functor_derived>::type 
      local_domain_t;
}
```
# Developer's Guide

