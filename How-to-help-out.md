# How to help out
There is multiple ways of helping to improve the Shadowrun5e FoundryVTT System that don't include straight up JavaScript development:
* Report Issues / Enhancements
* Content
* Translations

General system discussion can be had on the general [FoundryVTT Discord](https://discord.gg/foundryvtt) in the _shadowrun5e _channel.

All changes and improvements made will be attributed to the community members involved.

The FoundryVTT application folders can be found by opening the context menu on a running Foundry taskbar symbol (Windows) and using the 'Browse User Content' entry.

## Issues / Enhancements
Discussion of issues and enhancements on the FoundryVTT Discord server is a valid way to help improve the system, yet as soon as a discussion get's concrete it's more efficient to create [Github issues](https://github.com/smilligan93/SR5-FoundryVTT/issues) allowing for better tracking of remaining problems and todos. Please search the issues / enhancements there for existing entries and comment on them, should they match up.

## Content
While we can't provide a complete set of content like weapons, armor or general gear, due to licensing considerations, there is the possibility for content that isn't copied from the rulebooks to be included with the system. These can include custom templates for NPCs, grunts or roletables for whatever comes to mind. Please keep in mind that content that is copied by name most likely can't be included, no matter how iconic it might be. Also consider not including any icons, pictures or avatars without allowed usage of the original creator.

Should you want to provide content, please create a Github issue and / or discuss your packs on the Discord. The easiest way of sharing content is to create and export a compendium pack.

## Translations
There have been amazing community efforts regarding translating the system. All Translations are included with each system installation and can be found under _dist/locale_ with a folder and _JSON-file_ for each. **Please be careful when updating the system with changes made to files, since a system update will overwrite all changes made!**

Sometimes there is confusion about the difference between the _dist/locale_ and _locale_ directories. Both contain the same files. However for changes to appear only the _dist/locale_ files are relevant, while the _locale_ are used during development and copied over what's in _dist/locale_ later.

Should you want to improve an existing translation you can edit the JSON-file, test your changes and provide them with a Github issue. In case you want to directly include them with a Github pull request, place your changes in the _locale_ folders instead of the _dist/locale_.

For new languages without any existing translations you can either overwrite an existing language file until completion or add your language to the system.json file within the shadowrun5e system directory. Refer to the other languages defined there for reference, while using FoundryVTT language shorthands and names.

## Development
The main development workflow uses a build system using npm and gulp with Github pull requests required for changes made. None of this is required for issues, content or translations described above! This process can be involved and should a step fail with errors please search the web first.

Shadowrun5e uses Typescript, npm with gulp and git. Follow these installation manuals: 
* [https://www.npmjs.com/get-npm](https://www.npmjs.com/get-npm)
* [https://github.com/git-guides/install-git#:~:text=To%20install%20Git%2C%20navigate%20to,installation%20by%20typing%3A%20git%20version%20.](https://github.com/git-guides/install-git#:~:text=To%20install%20Git%2C%20navigate%20to,installation%20by%20typing%3A%20git%20version%20.)

Afterwards follow these steps using your terminal (cmd.exe on Windows):
* `npm install --global gulp-cli`
* Follow this manual on how to work with a Github forking and cloning, git branches and Github pull requests ([https://opensource.com/article/19/7/create-pull-request-github](https://opensource.com/article/19/7/create-pull-request-github))
* `cd <the_cloned_fork_directory>`
* `npm install` (this will take a while)
* `gulp watch`
* Start developing

There are multiple gulp tasks available to help development:
* watch => rebuild the system after a change is detected
* build => rebuild the system once, manually
* link => See section below

In general the application within FoundryVTT will use what's the build process puts into _dist/_, while most else isn't needed to function but only to provide sources.

### Linking the dev and system folder
It's helpful, but not strictly necessary, to place your development folder separate from the FoundryVTT system folder as a system update will overwrite your development folder otherwise. This can be done with linking the two.

For the `gulp link` command to work, you need to include the following file as _foundryconfig.json_ directly underneath your development shadowrun5e system directory.
`{
  "dataPath": "C:\\Users\\<addYourUserHere>\\AppData\\Local\\FoundryVTT\\",
  "linkTargetDirName": "shadowrun5e"
}
`

Afterwards open a terminal (cmd.exe on Windows) with administrative permissions ([see here for help](https://www.howtogeek.com/194041/how-to-open-the-command-prompt-as-administrator-in-windows-8.1/)):
* `cd <the_cloned_fork_directory>`
* `gulp link` (should this fail, remove the existing shadowrun5e system or check for administrative permissions)

You should see a success message and a little arrow symbol on the shadowrun5e folder within the FoundryVTT _Data/systems_ directory. Now you can use the Gulp watch-Task as described above. This needs to be repeated after each Shadowrun5eVTT system update.
