# Active Effects and shadowrun5e

It's strongly recommended to use the [Autocomplete Inline Properties](https://foundryvtt.com/packages/autocomplete-inline-properties] module, to directly see what data fields there are and what kind of values they contain.

With the AIP module installed it's a lot easier to find what you'd like to modify, yet the way active effects in shadowrun5e and FoundryVTT systems in general work, is still a rather technical and to find the wanted value might take a bit of time.

Generally, you can add an effect to an actor by either
* manually creating it on the actor, either as passive or temporary or
* creating an item with an active effect, set to transfer to the actor, and giving it to an actor, adding the effect in the process.

Also generally, avoid the .value fields for now, since they often are overwritten by system and won't show added effects on them.

## An example

This effect is connected to an item (created in the sidebar) adding it's affect as soon as the actor holds that item:
![image](https://user-images.githubusercontent.com/146255/132635484-2df98c14-d8e7-4a05-9543-9d3d69af0215.png)

## Actor data structure

While some data structures are more self explanatory, some are less so.

### Attributes
data.attributes.<attributeName> contains all attributes, with 
* base containing the base value,
* temp containing the temporary value and
* value containing the calculated resulting value. 

**Note:** value can't be used, as it's overwritten by the system during calculation.

### Skills
data.skills.active. contains all active skills, however custom skills will be shown if a random id, and will only have their skill name visible when checking each skills name field.
* base containing the base skill level
* value containing the calculated resulting skill level

**Note:** value can't be used, as it's overwritten by the system during calculation.

### Global modifiers
data.modifiers contains all global modifiers and can be directly modified.

### Armor
Use the global modifier field data.modifiers.armor

### Success test pools
Some Shadowrun modifiers will need to modify not the skill level but the resulting testing pool 'all social skill tests'. This is currently not possible.

