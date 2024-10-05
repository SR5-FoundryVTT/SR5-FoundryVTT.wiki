The main development workflow uses a build system using npm and gulp with Github pull requests required for changes made. Should you have issues while setting it up, please web search first.

Shadowrun5e uses Typescript, npm with gulp and git.

You'll have to install node.js and git: 
* Node v18: [https://nodejs.org/download/release/v18.18.2/node-v18.18.2-x64.msi](https://nodejs.org/download/release/v18.18.2/node-v18.18.2-x64.msi)
* [https://git-scm.com/download/](https://git-scm.com/download/)

In order for your local Foundry to use your dev environment, you either have to clone into the <foundryData>/Data/systems/shadowrun5e folder or (prefered) link your dev environment folder with it. Linking will prevent a FoundryVTT system update overwriting it.

Follow these steps using your terminal (cmd.exe on Windows):
* `npm install --global gulp-cli`
* Follow this manual on how to work with a Github forking and cloning, git branches and Github pull requests ([https://opensource.com/article/19/7/create-pull-request-github](https://opensource.com/article/19/7/create-pull-request-github))
* `git clone <the_fork_url_on_your_github`
* `cd <the_cloned_fork_directory>`
* `npm install` (this will take a while)
* `gulp watch`

There are multiple gulp tasks available to help development:
* watch => rebuild the system after a change is detected (code and `/public` data)
* build => rebuild the system once
* link => See section below

The resulting application used for FoundryVTT will only use contents in `/dist`.

## Linking the dev and system folder
It's helpful, but not strictly necessary, to place your development folder separate from the FoundryVTT system folder as a system update will overwrite your development folder otherwise. This can be done with linking the two. For both options to work, the shadowrun5e system can't be installed in your local Foundry.

### Option A: gulp link
For the `gulp link` command to work, you need to include the following file as _foundryconfig.json_ directly underneath your development shadowrun5e system directory.
`{
  "dataPath": "C:\\Users\\<addYourUserHere>\\AppData\\Local\\FoundryVTT\\",
  "linkTargetDirName": "shadowrun5e"
}
`

### Option B: (Windows) mklink
Instead of using the built in `gulp link` command, you can also execute this from within your `cmd` or `Windows Terminal`:
`mklink /D "C:\Users\<yourUser>\AppData\Local\FoundryVTT\Data\systems\shadowrun5e" "<yourClonedRepoPath>"`

<yourClonedRepoPath> must be the cloned repository that includes the `dist` folder within it.

## ESLint / Prettier

This project uses ESLint and Prettier to enforce code style and formatting.

It is strongly recommended to set up Prettier and ESLint in your IDE to run automatically as you develop. ESLint is also ran as part of the PR build pipeline.

The relevant commands are:
 * `npm run lint`: Run the linter, outputting all errors and warnings
 * `npm run lint:fix`: Run the linter, fixing all errors and warnings it can auto-fix and outputting the rest
 * `npm run lint:errors`: Run the linter, outputting only errors
 * `npm run lint:errors:fix`: Run the linter, fixing all errors it can auto-fix and outputting the rest
 * `npm run prettier`: Run prettier, auto-formatting your changeset

## Unittesting
There is unit testing support using the FVTT Quench module. It's encouraged to do some unit testing where possible but it's not mandatory. 
Rule modules should always contain some testing, while flow modules are encouraged to. 
Any application layers don't need testing. 

See the structure section for some broad overview over different layers / modules.

## Extending compendium contents

FoundryVTT uses nedb to implement their compendiums, internally called packs. These nedb's are build from scratch on each release and need source document json files to be built from.

If changes are to be made on compendium items, you can either make those directly within their source file underneath `./packs/_source` or using Foundry GUI. To make these changes persistent, extract compendium content to their source using `node ./utils/packs.mjs package unpack`. Since source documents are stored using their name, be careful when changing that and compare their on disk name with expectations.

Since nedb packs aren't stored in git, changing pack contents will trigger changes for system compendiums as soon as the next GitHub release workflow is triggered.