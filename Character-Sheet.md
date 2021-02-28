The character sheets allows you to manage your character. It is divided in several sections which are described below: The header section, tabs for actions, skills, gears, magic, matrix, bio, social and misc. The sheet calculates a lot of things automatically for you, however you are still able to override those things using the modifiers in the misc tab. 

### General tipps
Before we go into details about each section, here are some general tipps for using the sheet.
- Most entries of the character sheet are clickable and will allow you do to roll a test (like skills, weapons etc.). If the entry does not have an associated action, it will simply post its data to the chat for everyone to see (like a SIN)
- Right clicking typically deselects a condition monitor or other similiar "counter"
- If you want to quickly get your character data in, check out the [chummer character importer](https://github.com/smilligan93/SR5-FoundryVTT/wiki/Chummer-Import)
- If you want to add predefined items, check out the compendium importer
- If you want to add modifiers, check the "Misc" tab.

### Header section
The header shows basic information about your character. All fields in this section are auto calculated from your characters stats. 
- Left click on the physical or stun track to add damage (right click to remove it). Wound penalties will be automatically applied to your checks. - If all boxes of physical track are full, the overflow track will be shown. 
- Clicking on the stun or physical track label will allow you do to a healing check.
- You can select your perception / initiative mode on the right side. Initiative is automatically rolled for you at the start of the combat. You cannot roll it manually at the moment. If you select the little circle, edge will be used for the initiative roll.
- Keep track of your remaining edge with the edge counter
- You can roll general attribute based tests by clicking on the respective label (e.g. judge intentions)
- The dice symbol will allow you to do a general test
- Change your characters mugshot by clicking on the image.
- Double clicking the top bar will minimize the sheet. Useful if you have multiple characters open.



 
### Header area
- Limits are top right, **auto-calculated**
- Wounds appear in the top right when applicable, **auto-calculated**
- Stun and Physical Tracks start at 0 and go up to _fill_ the track, **auto-calculated**
  - _(This was changed in version 0.5.3... or somewhere in that version area)_
  - clicking on the appropriate track will perform the appropriate healing roll
- Movement (walk / run / srpint), **auto-calculated**
- Edge can be rolled, explicit uses of edge _should_ decrement edge value
- Initiative can be selected from the dropdown, checkbox toggles **Blitz (edge)** usages
- Essence is based on cyberware from gear, **auto-calculated**
#### Roll Line
- Each link can be rolled
- Drain appears if Emerged or Awakened is selected
- Dice Icon in the middle provides just a regular "Shadowrun5e" roll
### Skills tab
#### Attributes
- Attributes can be rolled, value provided should be the total "permanent" value
  - +Tmp field is for temporary changes from the current situation. This also affects the appropriate limit.
    - There is currently no way to increase an attribute and **not** have it affect the limit
#### Skills
- Hidden by default if they're value is 0
- Clicking the **Active Skills** header will show them all
- Rolling on a skill that has a value of 0 will default automatically
- Language and Knowledge skills can be added on the right
### Actions Tab
- Actions are displayed in a list similar to other gear locations.
- See Gears tab for how to roll them
### Gears Tab
- Gear is displayed in order, weapons to start.
- Mousing over the Item icon should turn into a dice-like icon. Clicking that will post the Item Card to chat.
- Clicking the name of the item will display the description of the item.
- Equipping items have certain effects.
  - Armor - Calculates Armor value
  - Device - Calculates Matrix attributes in the matrix tab
  - Cyberware - Calculates Essence attribute and have actions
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