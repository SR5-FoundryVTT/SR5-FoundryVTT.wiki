In general, follow [Dev, Releases and Branching](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Dev,-Releases-and-Branching) for release branches and the master branch.

In order to then do an actual release:
1. Change the `system.json` version. This is only necessary so dev builds have the most up to date major version.
2. Merge the current `release/x.y.z` branch into `master`
3. Create a new GitHub release
4. Set the new version as the release git tag: `0.27.2` This will directly be injected into `system.json`.
5. Use the GitHub feature to pull in all commit message since last release (Commits should be usable as changelog entries, otherwise clean up). For bug fix releases I tend to include all bug fix and feature changelogs for the last major version (0.27.2 will contain 0.27.1 and 0.27.0 as well).
6. Publish release as 'latest'

This will trigger the release action that will 
* build the system packs, 
* inject information into `system.json`, 
* attach the zipped up system archive to the release and 
* at last call the [Foundry Package API](https://foundryvtt.com/article/package-release-api/).

Once the action has completed the new system version is available through Foundries package management.

## FUBAR Release?
Should a release cause major issues, the release can be redacted by:
- setting the release as not 'latest' or deleting it outright
- removing system version from the Foundry VTT package admin interface

This should only be done if removing the release itself doesn't cause issues with the older version not supporting introduced schemas in it.