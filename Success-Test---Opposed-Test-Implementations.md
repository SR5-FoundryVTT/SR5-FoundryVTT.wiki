# Structure and Components

The general design of testing implementations in the system is meant to be data driven and user configurable. Both values and tests are supposed to be configurable by users and modules to provide their own actions and test implementations with the system handling both seamlessly.

* `SuccessTest` handles both FoundryVTT flows and rules around testing (see `SuccessTest.ts`)
    - uses it's test data to prepare a role using `TestDialog`
    - can be used standalone without all other components
    - updates it's values, modifiers, effects before rolling based on user selection on that dialog
    - sets up FoundryVTT flows (dialog, chat result message, test data storage, chat test events)
* Each test implementation provides a sub-class of `SuccessTest` extending it's behavior (see `OpposedTest.ts`, `RangedAttackTest.ts`, `SpellCastingTest.ts`)
    - these provide default action values for action skills, attributes, modifiers, categories and more
    - a test is started using it's `#execute()` method

* `TestDialog` handles rendering pre-test dialogs and updates test data before a test is rolled (see `TestDialog.ts`)

* `TestCreator` creates test data and test instances based on action data and documents given (see `TestCreator.ts` and `game.shadowrun5e.test`)
    - `TestCreator#fromXxx()`-methods provide starting points for test creation
    - test data contains everything a test implementation needs
    - test implementations (`SuccessTest` and it's sub-classes) are created from a registry (`game.shadowrun5e.tests`)

* `actions` provide data sources for tests
    - what test to use by `TestCreator` to create a test instance with (active, active follow up, oppose, oppose resist)
    - what values to use when testing with a document

* `actions` can be created by
    - hard coding their data using the `DataDefaults.actionRollData` helper (see `game.shadowrun5e.data`)
    - using item types with action data (actions, weapons, spells, ...)

* The test registry must provide references to all available test implementations (see `hooks.ts`)
    - contains all tests in all variants (active, opposed, followup, resist)
    - can be extended by modules to add new (or modify existing) test implementations

![grafik](https://github.com/user-attachments/assets/eee0f425-455d-4055-a126-a56334e687b1)

## Test Registry and Modules
Modules can register their own test implementations. For a complete example check this boilerplate module: https://github.com/taMiF/sr5-workshop/tree/main 

- How to create a custom test: https://github.com/taMiF/sr5-workshop/blob/main/src/tests/CustomTest.mjs
- How to register a custom test: https://github.com/taMiF/sr5-workshop/blob/e80e97aeef302091e6bee184a44cacf1c1a87614/src/utils/tests.mjs#L28

## Issues and future developement
* Test data is stored in chat message flags, making long running tests both difficult to access later on and their data can be lost when the message is deleted
    - Instead a global test data storage would allow for long ronning tests to be access without having to see any of it's chat messages
* `SuccessTest` and `OpposedTest` are overburdened with responsibility
    - Use more composition to implement FoundryVTT flows (chat message creation, chat test events, module support), leaving mostly glue code and rules handling
    - Maybe strip out complex execution flows (re-execute using edge, extended tests)
* Some test data is a bit messy or unclear
    - test.data.values.* vs test.data.*
    - netHits vs againstNetHits. The first being for each test locally, no matter if active or opposed. The latter being what rule books describe as 'net-hits'
* Test Dialog Code would be better as a optional / selectable list
