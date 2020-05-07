### Versioning
This repository uses the [semantic-release](https://github.com/semantic-release/semantic-release) tool in order to automatically produce properly-versioned releases. Please consult publicly-documented guidelines on semantic versioning to understand the criteria for when a semantic major.minor.patch release should roll each segment of the version.

### Release Pipeline
Releases are run as part of the pipeline only on the 'master' branch after all tests and builds have run. The semantic-release tool will analyze previous releases and commit messages to determine if a new release is applicable (see section below on commit messages). The release itself will call scripts ci/prepare-release.sh and ci-publish-release.sh to perform release setup (such as renaming items with the release version) and publish any necessary artifacts. It will also create and tag a release in this Github repository and automatically populate a usefully summary of updates/changes in the release (also based on the commit messages).

### Commit Messages
Commit messages are very important to the versioning of this repository (At least once they are merged into the master branch. Commits may be named anything on development branches as long they will be squashed and/or given proper commit messages by the time they merge into master). Commits making changes to code functionality should be prefaced by one of the following:
- feat: my commit message content (bump the minor version for a new feature/functionality)
- fix: my commit message content (bump the patch version for a bug fix)
- perf: my commit message content (bump the patch version for a performance improvement)

For now, there will be no bumps to the major version until the initial development phase is complete and version 1.0.0 is released. When the time comes, this document will (hopefully) be updated to describe how a breaking change can be documented that should result in a major version bump.

Commits without one of these tags are allowed, but only if there is no functional change to the released build. If one of the aforementioned tags is not present, code pushed to master simply won't trigger a release. It is still encouraged to tag such commits with a relevant prefix such as the following to make clear what the commit does (plus some of these may be customized to trigger patch releases or release docs in the future):
- test: not changing functionality, just adding/changing test coverage
- refactor: refactoring code without changing functionality or performance (should this trigger a patch?)
- docs: update documentation without changing functional code
- style: fix/improve code syntax without changing behavior

Finally, since the release script will automatically populate release notes from commit messages, it is best to keep them brief and descriptive, and if you remember and are as pedantic as I, capitalize the first character after the 'feat: ' or 'fix: ' prefix since the text following it will be placed directly in the list of features/fixes when it is released. If more detail is needed for a commit, it can be added on subsequent lines since only the first line is added to the release notes.