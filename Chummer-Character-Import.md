The chummer import allows you to quickly import your chummer character into foundry. This page describes how to do it and what to be aware of. The Chummer Import should be considered Experimental.

### A few rules to follow
**The Import Is Not Perfect** 

- Don't import to the same character sheet multiple times without unchecking the appropriate boxes.
  - The importer does not check to see if it's going to duplicate things
  - If you import twice you will have a lot of duplicated items and need to manually delete those.

### How to import your character
The importer itself is found in the 'Misc' tab on the character sheet. Here is how to import your character from chummer into foundry.

1. In chummer, set your language to english ("Tools" -> "Options" -> "Global options" -> Select language)
2. In chummer, set your character as created if you have not done so yet ("File -> Save as created")
3. Afterwards, export your character from chummer via "File -> Export". Copy the text from the text box. No need to save the file.
4. In foundry, open the actor sheet, go to the 'Misc' tab and click on the 'Import Character' button
5. (optional) Select the checkbox with what you want to import. If this the first you import your character, leave all checkboxes as selected.
6. Paste the text from the chummer export window into the foundry text field and click the 'Submit' button.

Your character data will now be imported and the sheet will be updated with the data from chummer.

#### A note on languages
The importer only supports english at the moment. You can try to import other langugages, but beware a lot of things will break (e.g. attribute and skill import). 

### What is imported
The following things are imported
- Basic information (e.g. name, karma, nuyen, description) 
- Attributes and skills (action, knowledge and language skills)
- Gear (weapons, armor, devices etc., however see below for more details) 
- Adept powers and spells
- Qualities, Contacts, Lifestyle
- Some modifiers like bonus initiative from cyberware, bonus to attributes from bioware etc.

### What is not imported or not imported correctly (main points)
The following things are NOT imported
- All kind of item mods. For example weapon accessories (e.g. smartgun system) or the installed mods in cyber eyes / limbs. The exception to this are armor mods.
- A lot of bonuses from adept powers / cyberware are not automatically applied.
- Vehicles
- Bound Spirits
- Alchemical preparations spells
- Limits are set to a fixed value on melee weapons
- Mugshots
- There are several things that the system does not yet support, e.g. like metamagic from initiation. Obviously this info is also not supported.

### What to do after the import (some examples)
- Make sure that the bonuses from various sources like adept powers, cyberware etc. are applied correctly. The importer only does some basic things here. You can add various bonuses under the 'Misc' tab.
- Manually add the things that are not imported, if you need them (see above). The item compendium can be useful for that.
- Equip / unequip the gear that you want. Most of the time chummer has everything marked as equipped, which is probably not what you want.