GridTools doesn't have a fixed release cycle, but will release important patches and new features as they become available.

We use the following version scheme: X.Y.Z, where X=major, Y=minor and Z=patch as usual. Patch versions are backward-compatible while minor versions might break public API, i.e. this is not semantic versioning. Bug fixes might be ported back to a older minor release versions, if simple, but there is not guarantee.

## Minor releases

The following describes the steps for making a GridTools major or minor release, patch releases are described afterwards.

1. Ensure that documentation is up-to-date and fix if needed.
2. Write release notes (if the gate-keeper did a good job, they items can be taken from the commit messages). TODO: Do we put them as part of the repo or just on github?
3. Check if the CMake version number matches the planned release version and update if necessary.
4. Compile the documentation and update the github-pages with the new documentation.
5. Create the release on Github targeting the current master.
6. Branch from the current master and push a branch `branch_vX.Y` from which patch versions can be released.
7. Update the CMake version number in the `master` branch to the next minor release.


## Patch releases

The following describes the steps for making a patch release.
1. Cherry-pick a bugfix to the branch `branch_vX.Y` from which a patch release should be made.
2. Update CMake version number in the branch.
3. Write short release notes.
4. Create the release on Github targeting the current branch.
