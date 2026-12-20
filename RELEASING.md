# Release process

`main` is the only branch. It holds the source of the latest release, and each
release is tagged `vX.Y.Z` on the commit it was built from. CI tests every push
to `main`; it does not publish anything.

A release, by the maintainers:

1. Set the version in the package metadata and the runtime version constant,
   and describe the changes in [CHANGELOG.md](CHANGELOG.md), breaking changes
   first.
2. Run the local checks from [CONTRIBUTING.md](CONTRIBUTING.md), push to `main`
   and wait for CI to pass.
3. Tag the commit `vX.Y.Z`, push the tag and publish the matching GitHub Release.
4. Build the archive from the tagged commit and publish it to PyPI.
5. Install the published package in a clean environment and run the documented
   examples against test data.

Python and TypeScript releases are independent, but follow the same API version.
