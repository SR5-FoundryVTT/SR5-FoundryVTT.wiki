The system API is available for all modules and macros underneath `game.shadowrun5e` and contains these classes and helpers:
* `test`: Reference to the [TestCreator](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/blob/master/src/module/tests/TestCreator.ts) helper, providing easy access points to create success test rolls
* `data`: Reference to the [DataDefaults](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/blob/master/src/module/data/DataDefaults.ts) helper to create often used data structures
* `modifers`: Reference to the [DocumentSituationModifiers](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/blob/master/src/module/rules/DocumentSituationModifiers.ts) class to modify existing situational modifers
* `tests`: Reference to all test implementations available to the system. All are sub-class of [SuccessTest](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT/blob/master/src/module/tests/SuccessTest.ts)
* `activeTests`: Reference to all test implementations to be used as active tests by the system. These will show up on the action selection for active tests and must also be available under `tests`
* `opposedTests`: Reference to all test implementations to be used as opposed tests by the system. These will show up on the action selection for opposed tests and must also be available under `tests`
* `resistTests`: Reference to all test implementations to be used as resistance tests by the system. These will show up on the action selection for opposed resist tests and must also be available under `tests`
* `followedTests`: Reference to all test implementations to be used as follow up tests after the active test by the system. These must also be available under `tests`

Additional APIs exist but are mostly internal in nature:
* `inputDelay`: Time in ms between inputs and they're results on screen. Used for the skill search feature and multi character input languages.
* `SR5Actor`, `SR5Item`, `SR5ActiveEffect`, `SR5Roll`, `rollItemMacro`and `rollSkillMacro` references to the FoundryVTT documents used by the system as well as macro helpers
* `storage`: Reference to the global storage of the system allowing reading and changing of individual storage values