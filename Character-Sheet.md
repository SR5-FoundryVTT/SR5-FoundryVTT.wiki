The character sheets allows you to manage your character. It is divided in several sections which are described in detail below. The sheet calculates a lot of things automatically for you, however you are still able to override those things using the modifiers in the misc tab. 

### General tips
Before we go into details about each section, here are some general tipps for using the sheet.
- Most entries of the character sheet are clickable and will allow you do to roll a test (like skills, weapons etc.). If a list entry has an icon, click on the icon to perform the test. If the entry does not have an associated action, it will simply post its data to the chat for everyone to see (like a SIN). To learn more about tests, see the [Testing and Rolls section](https://github.com/smilligan93/SR5-FoundryVTT/wiki/Testing-and-Rolls)
- Right clicking typically deselects a condition monitor or other similiar "counter"
- If you want to quickly get your character data in, check out the [chummer character importer](https://github.com/smilligan93/SR5-FoundryVTT/wiki/Chummer-Import)
- If you want to add predefined items, check out the compendium importer
- If you want to add modifiers, check the "Misc" tab.

### Header section
The header shows basic information about your character. All fields in this section are auto calculated from your characters stats / gear. 
- Change your characters mugshot by clicking on the image.
- Left click on the physical or stun track to add damage (right click to remove it). Wound penalties will be automatically applied to your checks. - If all boxes of physical track are full, the overflow track will be shown. 
- Clicking on the stun or physical track label will allow you do to a healing check.
- You can select your initiative mode on the right side. Initiative is automatically rolled for you at the start of the combat. You cannot roll it manually at the moment. If you select the little circle, edge will be used for the initiative roll.
- Keep track of your remaining edge with the edge counter. You can do an edge test by clicking on the label.
- You can roll general attribute based tests by clicking on the respective label (e.g. judge intentions)
- You can also roll defense, armor and soaks tests from here. The armor value is calculated from the equipped gear. 
- If you marked your character as Awakened or Emerged in the misc tab, you can also roll Drain tests from here.
- The dice symbol will allow you to do a general test
- Double clicking the top bar will minimize the sheet. Useful if you have multiple characters to manage.

### Actions Tab
In this tab, you can configure custom actions which are frequently coming up but not covered by the character sheet. 
- After adding an action, click on the image in front of the entry to trigger them. 
- You can add predefined actions from the compendium packs. 
- You can drag and drop actions to your macro bar for quick access.

### Skills tab
In the skill tab you can roll attribute and skill tests. 
- Do an attribute or skill test by clicking on the text. Skills with rating 0 will automatically default.
- Below the attribute name on the left side is the permanent attribute value. Use the box on the right for temporary modifications of the value.
- There is currently no way to increase an attribute and **not** have it affect the limit
- You can also add skill specializations and other bonus from e.g. adept powers here
- Clicking the **Active Skills** header will only show skills with rating greater than 0. 

### Gears Tab
The gear tab contains all your equipment and ware. Clicking on a gear entry will reveal some stats about it. Clicking on the pencil icon will allow you to edit the details of the item.

Gear can be equipped to affect your characters stats (e.g. armor). To equip gear, click on small circle on the right of the quantity field. 
- Equipped armor will add to your armor value.
- Equipped devices will affect your matrix attributes and matrix condition monitor in the 'Matrix' tab. Make sure to equip only one device.
- Equipped cyberware / bioware will affect your essence.

#### Weapons and Ammo
Weapons can receive modifications for recoil, precision and dice pool. These will be taken into account when you fire the weapon. You can also put ammo into a weapon. To put ammo into a weapon, drag and drop the ammo from your gear list to the opened weapon dialog. It will then appear under the Ammo tab. You can now use the ammo by selecting the small circle on the left. Ammo modifiers will automatically be applied to your tests.

In order to fire a weapon, simply click on the icon on the left of the weapon name. If you selected a target on the canvas (right click on the target token as a player), it will trigger the firing workflow and let`s your opponent roll the appropriate defense and soak tests. 

### Magic Tab
- Only shows if actor is set as Awakened
- Powers and Spells are displayed here.
- Rolls similar to Gear

### Matrix Tab
- Hot Sim changes the matrix initiative and adds a +2 to "matrix rolls"
- Running Silent adds a -2 to "matrix rolls"
  - determines if it's a matrix roll by the limit

### Bio Tab
- Metatype can be input here (no impact on the sheet)
- Description is underneath

#### Qualities
- Has actions on the items
- Rolls similar to Gear

### Social Tab
- SIN, Lifestyles, and Contacts
- Rolls similar to Gear

### Misc Tab
- A lot of the sheet auto-calculates things, overrides can be found in the Misc tab
- Chummer Import - See Chummer Import section
- Awakened and Emerged can be selected in Misc Tab
- Drain resist can be selected there as well, any attribute can be selected (combines with willpower)