There are multiple ways of helping to improve the Shadowrun5e FoundryVTT System that don't include straight up JavaScript development:
* Report Issues / Enhancements
* Content
* Translations

General system discussion can be had on the general [FoundryVTT Discord](https://discord.gg/foundryvtt) in the _shadowrun5e _channel.

All changes and improvements made will be attributed to the community members involved.

The FoundryVTT application folders can be found by opening the context menu on a running Foundry taskbar symbol (Windows) and using the 'Browse User Content' entry.

## Issues / Enhancements
Discussion of issues and enhancements on the FoundryVTT Discord server is a valid way to help improve the system, yet as soon as a discussion gets concrete it's more efficient to create [Github issues](https://github.com/smilligan93/SR5-FoundryVTT/issues) allowing for better tracking of remaining problems and todos. Please search the issues / enhancements there for existing entries and comment on them, should they match up.

## Content
While we can't provide a complete set of content like weapons, armor or general gear, due to licensing considerations, there is the possibility for content that isn't copied from the rulebooks to be included with the system. These can include custom templates for NPCs, grunts or roletables for whatever comes to mind. Please keep in mind that content that is copied by name most likely can't be included, no matter how iconic it might be. Also consider not including any icons, pictures or avatars without allowed usage of the original creator.

Should you want to provide content, please create a Github issue and / or discuss your packs on the Discord. The easiest way of sharing content is to create and export a compendium pack.

## Translations
There have been amazing community efforts regarding translating the system. All Translations are included with each system installation and can be found under _dist/locale_ with a folder and _JSON-file_ for each. **Please be careful when updating the system with changes made to files, as a system update will overwrite all changes made!**

Sometimes there is confusion about the difference between the _dist/locale_ and _locale_ directories. Both contain the same files. However for changes to appear only the _dist/locale_ files are relevant, while the _locale_ are used during development and copied over what's in _dist/locale_ later.

Should you want to improve an existing translation you can edit the JSON-file, test your changes and provide them with a Github issue. In case you want to directly include them with a Github pull request, place your changes in the _locale_ folders instead of the _dist/locale_.

For new languages without any existing translations you can either overwrite an existing language file until completion or add your language to the system.json file within the shadowrun5e system directory. Refer to the other languages defined there for reference, while using FoundryVTT language shorthands and names.

## Development
Check the README-DEV.md for a quick guide for sr5e system developement.

## Undocumented features
These are working features that aren't documented and / or not very visible in game.

- ammo reloading and how it affects ammo on items (and not on characters)
- How to use hosts
- How to use IC
- How to add matrix marks using actions / manualy
- Targeting tokens on attack actions
- Settings and what they do in detail
- How to use actions and alter test default skill/attribute values