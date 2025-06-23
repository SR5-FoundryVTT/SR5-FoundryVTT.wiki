# Dev
- By default only few developers will have full Contributor level access to the SR5-Foundry main repo
- If you want to contribute, please create your own fork, keep that's fork `master` branch up to date and work on branches on that fork. Once ready, create a pull request to the main repo.

# Releases

Releases follow this general strategy:
- 0.xx.0 versions are feature releases and contain new features and bug fixes (mostly long term bugs)
- 0.00.x versions are bug fix releases and contain bug fixes only (mosty short term bugs)

In order to release a new version you have to:
* (if necessary) Merge the `release/`-branch into `master`
* Run the Quench (FoundryVTT module) testing suite within Foundry
* Create a new GitHub release through the releases overview
* Set the GitHub release tag on `master` to the new system version (format m.ff.b: Example 0.22.0)
* Greate changelog based on release commits (manuel or with GitHubs 'Create changelog'-feature)
* Assure release is set to be 'latest'
* Publish release
* The CI/CD workflow will build and attach artifacts to the release and deploy it to the FoundryVTT API automatically

The `system.json` version on git is only necessary for the legacy `VersionMigration` system to function within dev environments. For release versions the GitHub release tag will overwrite the `system.json` version with the release tag.

# Branches

To allow for bug fix releases while having developement for new features create a `release/0.0.0`-branch and merge new features into that while bug fixes can be merged directly into `master`.

Pull requests can based on `master` or `release/0.0.0`, depending on what they contain.
