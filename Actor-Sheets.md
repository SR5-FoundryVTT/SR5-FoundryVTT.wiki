In Foundry, characters are represented by Actors. An Actor includes all the data relevant to that character. SR5 provides five different kinds of actors: Character, Spirit, Sprite, Vehicle/Drone, and IC. There is a sixth type, Critter, but it is primarily a legacy hold over; the Character type actor has all the same functionality and more.

The Actor sheet allows you to manage a character. It is divided in several sections which are described in detail below. The sheet calculates a lot of things automatically, however you are still able to override these statistics for total control (see [Active Effects](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Active-Effects) and the "Misc" tab description). 

![Character-type Actor Sheet in SR5 v0.14.1 under FVTT v10.312](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/assets/21128724/791b482f-df56-4a63-8257-d82c33aa032a)

# General Tips
Before getting into details about each section of the Character Actor sheet, here are some general tips for using an Actor sheet. To learn more about tests, see the [Testing and Rolls section](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Testing-and-Rolls)
* Many text-only entries (attributes and skills, etc.) on an Actor sheet are clickable and will prompt to roll a Test.
  * SHIFT+Click will roll without prompting for details.
  * CTRL+Click will post the description and other data to chat without rolling.
* Entries with Icons behave the same way as text-only when you click on the icon, including SHIFT+Click and CTRL+Click. If there's no Action built-in (e.g. a SIN, a Lifestyle) or configured, clicking on an icon is the same as CTRL+Click - it shares the description to chat.
* Reset a Condition Monitor or other similiar counter bar (Edge) by right clicking on it. It doesn't have to be a filled-in box, anywhere in the bar will do.
* To quickly get a character's data in, check out the [Chummer character importer](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Chummer-Import)
* To add predefined items from Chummer's raw XML datafiles, check out the [item compendium importer](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Item-Compendium-Import)
* Double clicking the top bar will minimize the sheet. Useful if you have multiple characters to manage.
* To add ad hoc dice pool modifiers without using [Active Effects](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Active-Effects), check the "Misc" tab.

## Embedded Items
Most tabs on an Actor sheet can have embedded [Items](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Item-Sheets). These Items function in generally similar ways.
* Clicking an Item's icon will prompt a Test using that item (if it has a Test configured), otherwise it behaves as CTRL+Click.
  * SHIFT-Click will trigger a roll without prompting for details.
  * CTRL-Click will send the items description and details to chat without rolling.
* Clicking on an Items' name will show the description and data.
* These items can be altered in place via three small buttons to the right of the name.<br />![The Three Seashells in SR5 v0.14.1 under FVTT v10.312](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/assets/21128724/6481493e-6bd6-4800-a2be-74af352e701f)
  * The page-with-folded-corner opens the PDF or web reference embedded in the item.
  * The pencil-on-paper edits the item.
  * The trash-can deletes the item.

## Foundry Permissions
Access to [Actor](https://foundryvtt.com/article/actors/) information in Foundry is controlled by ownership permissions.
* **None** means the user cannot see the Actor in the sidebar at all and cannot view the Actor sheet.
* **Limited** will allow a userto see the Actor in the sidebar, the description from the [Bio Tab](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Actor-Sheets#bio-tab) and the Metatype set on the [Misc Tab](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Actor-Sheets#misc-tab).
* **Observer** will let the user rsee the entire sheet, but change nothing.
* **Owner** gives the user full control - GM users always count as Owner for everything.

# Character Actor Sheets
## Header
The header section appears regardless of the tab selected and shows basic information about the character. All fields in this section (except the sprint bonus) are auto calculated from the characters stats and gear. 
* Change the character's mugshot portrait by clicking on the image. Token artwork can be configured in "Prototype Token".
* Enter the character's name to the right of the image.
* The combat and spellcasting workflow can apply damage automatically, but you can also apply or remove damage manually by left clicking a box on the Physical or Stun. The Overflow track will appear when the Physical track is full. You can also right click anywhere on a track to clear it completely. Wound penalties will be automatically applied to appropriate Tests.
* Perform Healing tests by clicking on the Physical or Stun labels.
* Movement shows walking and running rates, calculated from Agility, along with a field to enter how many extra meters each hit from Sprinting provides.
* Select the character's Initiative mode &mdash; Meatspace, Matrix, or Astral &mdash; on the right side. Initiative is automatically rolled for each Combatant at the start of each Combat Round. (Combatants introduced in the middle of a round can be rolled manually.) Activating the round checkbox will apply the Blitz Edge action and roll 5d6, though the Edge will not be deducted automatically.
* Edge can be manually spent by clicking the boxes of the tracker. Clicking the label will make an Edge Test.
* Common Attribute-Only Tests (e.g. Composure, Judge Intentions, etc.) can be prompted by clicking on the text label.
* Defense, Armor, and Damage Resistance Tests are available in a similar fashion, plus Drane or Fade if the character is set to Awakened or Emerged on the [Misc tab](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Character-Sheet#misc-tab).
* The dice button in the middle will roll an ad hoc Test with arbitrary parameters.

## Actions Tab
In the Actions tab, you can create and configure embedded [Action Items](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Item-Sheets) for tasks that frequnetly come up but are not covered by other sections of the character sheet. 
* After adding an Action Item (either by pressing "+ Add") or dragging it to a character from a Compendium or sidebar directory, click on the image in front of the entry to trigger them. 
* You can also drag and drop Actions to your macro bar for quick access.

## Skills Tab
In the Skills tab you configure a character's Attributes and Skills, and trigger basic Tests using them.
* The character's three Inherent Limits (plus Astral Limit for Awakened) show at the top. Hovering over the text shows a popup indicating where some adjustements may have come from.
* Each of the attributes shows the calculated value (hovering over the large number shows how it's calculated). Special attributes are shown to the right and slightly below. Magic or Resonance will appear for Awakened or Emerged characters (configurable on the [Misc Tab](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Actor-Sheets#misc-tab)). Inherent Limits are automatically calculated from these values.
  * The left field under the attribute is for the permanent value, though it may be ignored if certain Active Effects override it.
  * The right field is for applying ad hoc temporary adjustments.
  * Clicking on the text label will prompt for a roll.
* Active Skills and Knowledge Skills can be entered here. The sheet will be prepopulated with the standard Active Skills, while there are no Knowledge Skills by default.
  * Skills can be added to any of the categories by pressign the "+ Add" button. This will prompt for a Name, a sourcebook reference, the base value of the skill, any special bonuses (though Active Effects can do that, too), and any specializations. Active Skills also include a field for primary linked attribute, while Language and Knowledge Skills infer the appropriate attribute from the category they're entered under.
  * Clicking the "Active Skills" header will only show skills with rating greater than 0. 
  * Clicking on the name of a skill will prompt a roll. Clicking on the name of a specialization will include the extra two dice in the roll.
    * SHIFT+Click will roll without prompting for details.

## Gear Tab
The Gear Tab shows the character's Weapons, Ammo, Armor, Bioware, Cyberware, Device, Equipment, and Modification [Item objects](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Item-Sheets). These items all function as other [Embedded Items](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Actor-Sheets#embedded-items) do, plus a few extra features unique to the Gear Tab.

A character's inventory can be divided into multiple inventory locations. New locations can be added with the "+ Add" button. This can be used to organize a characters possessions. You could have one for things left in a particular vehicle or lifestyle home. You could arrange equipment by usage such as one bundle for walking-around-town and a different one for full tactical assaults. Each item can only be assigned to one inventory location, though items assigned to "All" will appear in all other locations. "All" is good for things like implants that a character will have no matter how they're kitted out.

* The three ~~seashells~~ [buttons](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Actor-Sheets#embedded-items) are joined by two additional buttons.<br />![image](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/assets/21128724/52b13c8a-8e69-4c18-a8a8-bfad02de1370)
  * The circular button controls wether an item is equiped. For many item types, it does nothing at this time. Most importantly, it does not have any effect on wether or not an item's Active Effects are applied.
    * For Weapons, it impacts the Reach used in Melee Defense Tests
    * For Armor, in impacts Damage Resistance Tests.
    * For Bioware and Cyberware, only equipped items impact the character's Essence rating.
    * For Devices, only one can be activated and it affects the stats shown on the [Matrix Tab](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Actor-Sheets#matrix-tab).
  * The double-arrow button is used to assign Items to an inventory location as described above.

## Critter Powers Tab
If the character is flagged as a Critter on the Misc Tab, this tab appears. Any Critter Power [Embedded Items](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Actor-Sheets#embedded-items) the character has appear and can be controlled from here.

## Magic Tab
The Magic tab functions much like the Gear Tab, but for Adept Power, Spell, and Summoning [Embedded Items](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Actor-Sheets#embedded-items). It only appears for characters with Awakened/Emerged set to "Awakened" on the Misc Tab. Unlike the Gear Tab, none of these item types impact the character directly - see [Active Effects](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Active-Effects) for how to make things affect the character.

## Matrix Tab
The Matrix tab shows the character's currently equipped Device (from the Gear tab), its Matrix Condition Monitor, Matrix attributes and the available Program Items. If the character is set to Emerged on the Misc Tab, it shows Complex Form and Compliation items instead of Programs.
* The matrix attribute array is pulled from the character's device statistics. If the Device is configured as a cyberdeck, the attributes can be shuffled around.
* Activating "Hot Sim" changes the character's matrix initiative and adds a +2 to all Matrix Tests - anything using a matrix attribute as the limit.
* Activating "Running Silent" applies a -2 to all Matrix Tests - anything using a matrix attribute as the limit.
* Changing the active programs has currently no effect on the tests.

## Bio Tab
In the Bio tab features a text field for the character's description and is home to Quality-type [Embedded Items](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Actor-Sheets#embedded-items).

## Social Tab
In the Social tab, you can manage the character's SINs (including licenses), lifestyles and contacts.

## Misc Tab
In the misc tab, you can import the character from chummer, manage the character's general character statistics and override modifiers.
- The chummer import is described in the [chummer character importer](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/wiki/Chummer-Import) section
- Mark the character as Awakened or Emerged.
- Select the attribute for drain resist test (will be used in combination with willpower for tests).
- Add modifiers for various statistics like initiative, limits etc.
- You can also mark a character as a 'Grunt'. Grunts only have a combined health track instead of a separate stun and physical track to make managing them during combat simpler for you.