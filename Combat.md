Shadowrun5e for Foundry helps you simplify and speed up your combat encounters with the combat tracker and combat flows. This page goes through some typical examples to get you started. Of course you do not have to use these features, they just make your life easier. If you just want to do some basic tests and rolls, check out the [[testing and rolls|Testing-and-Rolls]] section instead.

### Combat tracker
The combat tracker helps you keep track of the initiative of all combat participants. 

To start an encounter, first place all actor tokens that you want in the combat on the scene. Next select all tokens, right click and toggle the combat state. The selected characters now show up in the combat tracker. In the combat tracker, you can now roll initiative for one or all characters. You are now ready to start the combat by clicking on "Begin combat". You can go from player to player by clicking on the next turn. The combat tracker will automatically reduce the initiative by 10 at the end of the phase and reroll initiative at the end of the combat round.

A few things to note:
- If you right click an entry in the combat tracker, you can manually set the initiative value
- The initiative is calculated based on the characters stats and the selected perception in the char sheet (meatspace, astral, matrix..)
- GM initiative rolls will either affect only NPCs or all actors (depends on the system setting for it)
- Should an actor enter combat or reroll initiative after the first initiative pass their resulting score will be reduced
- If you select full defense or a similiar option, the initiative is automatically reduced
- Wound penalties will only be applied at the beginning of the next combat round. You have to manually adjust initiative for the current combat round (see above)

### The weapon firing flow
The weapon firing flow helps you with attacking, dodging and soaking. Here is how you use it:

- First make sure that the characters are correctly set up with weapons, ammo / mods and of course armor (see the [[character sheet|Character-sheet] section for details). 
- Next select the target token that you want to hit (by right clicking on it on the scene). 
- Now click on the icon next to the weapon to start the test.
- The system will prompt you for your firing mode and then will roll your attack role. Distance, recoil and other mods from your weapon are automatically applied. A chat card will appear in the chat window showing you the result of the attack.
- The attacked player can now click on the 'Defense' button in the card to roll his defense roll. Firing modes, wounds etc. are automatically applied. 
- Afterwards the attacked player can immediately roll his soak test. Armor piercing from the weapon / ammo automatically reduces his armor value. The result of the soak roll is posted to the chat.
- If you want to apply the damage, click on the damage value in the chat card and apply the damage to the character.

### The casting combat spells flow
The combat casting flows helps you with spellcasting, resisting drain, defending against spells and soaking. Here is how you use it: 

- Make sure that you have set up your spell correctly. For example if you want to cast a fire ball, it is important that the spell is configured to 'combat'/ 'indirect' and the opposed test is set to 'defense'. The system will then determine that this is a combat spell and determine the armor piercing value automatically from the force of the spell. 
- Select a target (see above)
- Click on the icon next to the spell name and select the force of the spell. The results will be posted in the chat.
- After casting the spell, the drain resist is automatically shown. Results will be again posted to the chat. If you want to apply the drain damage, click on the damage value in the chat card. The system automatically calculates the type of damage (stun or phyiscal) based on the force of the spell.
- Similiar to firing a weapon, you can now roll defense and soak and then apply damage.

### Tips and tricks
- If you are using a weapon or spell with a splash radius, a target symbol will appear in the chat card. Clicking on it will bring up a circle template on the canvas to see who is affected by the spell.