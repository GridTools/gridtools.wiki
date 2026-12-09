GridTools doesn't have a fixed release cycle, but will release important patches and new features as they become available. GridTools uses [semantic versioning](https://semver.org/). All functionality which is described in the documentation can be considered public API. The gridtools/common folder is not API.

## Release

The following describes the steps for making a GridTools major or minor release, patch releases are described afterwards.

1. Ensure that documentation is up-to-date and fix if needed.
2. Write release notes (if the gate-keeper did a good job, they items can be taken from the commit messages).
3. Check if the CMake version number matches the planned release version and update if necessary.
4. Compile the documentation and update the github-pages with the new documentation.
5. Create the release on Github targeting the current master.
6. Test the test.pypi.org release which was created in the previous step with GT4Py or other useful test cases. If ok, to deploy to release pypi, go to _Actions_ and run the _Python Package Tests and Deploy_ workflow, targeting the release tag.
7. Branch from the current master and push a branch `release_vX.Y` from which patch versions can be released.
8. Update the CMake version number in the `master` branch to the next minor release.


## Patch release

The following describes the steps for making a patch release.
1. Cherry-pick a bugfix to the branch `release_vX.Y` from which a patch release should be made.
2. Update CMake version number in the branch.
3. Write short release notes.
4. Create the release on Github targeting the release branch branch.
5. Release the python package on PyPI. Same steps as above.

## Pre-release (Python package only)

It's possible to pre-release a current development version on PyPI (for example to test with downstream projects).
The version in `version.txt` is already the upcoming release `X.Y.Z`. CMake needs it to stay numeric, so the
pre-release suffix is added in `pyproject.toml` only, as a local change that is not committed.

1. In `pyproject.toml`, add a `result` line to `[tool.scikit-build.metadata.version]`. The number after `a` is one
   higher than the last pre-release of that version on PyPI:
   ```toml
   [tool.scikit-build.metadata.version]
   provider = "scikit_build_core.metadata.regex"
   input = "version.txt"
   regex = "(?P<value>.+)"
   result = "{value}a1"
   ```
2. Build the wheel from the repository root and revert the change:
   ```bash
   uv build --wheel -o dist .
   git checkout -- pyproject.toml
   ```
   Check that the file is `dist/gridtools_cpp-X.Y.Za1-py3-none-any.whl`. Never upload a wheel without the suffix:
   a version can be uploaded only once, so it would block the real release on (Test)PyPI.
3. Upload to TestPyPI (API token of the gridtools account on [test.pypi.org](https://test.pypi.org)) and check
   that it works as desired:
   ```bash
   uvx twine upload --repository testpypi dist/*
   ```
4. Upload to PyPI (API token of the gridtools account on [pypi.org](https://pypi.org)):
   ```bash
   uvx twine upload dist/*
   ```
