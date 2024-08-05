### `gameDef.pluginName`
- **Description**: The name of the plugin
- **Type**: string
- **Required**: Yes

### `gameDef.tutorialUrl`
- **Description**: The URL of the tutorial
- **Type**: string
- **Required**: No

### `gameDef.minPlayers`
- **Description**: The minimum number of players
- **Type**: integer
- **Required**: Yes

### `gameDef.maxPlayers`
- **Description**: The maximum number of players
- **Type**: integer
- **Required**: Yes

### `gameDef.backgroundUrl`
- **Description**: The URL of the background image
- **Type**: string
- **Required**: No

### `gameDef.loadPreBuiltOnNewGame`
- **Description**: If set to true, it will open the pre-built deck menu when the game starts
- **Type**: boolean
- **Required**: No

### `gameDef.vacantSeatOnNewGame`
- **Description**: If set to true, the user that created the room for the game will not be automatically seated in the player1 seat.
- **Type**: boolean
- **Required**: No

### `gameDef.actionLists`
- **Description**: Predefined action lists that care called using hotkeys, clicking on buttons, etc.
- **Type**: object
- **Required**: No

### `gameDef.announcements`
- **Description**: Announcements that are displayed to users in the 'Create Room' lobby
- **Type**: array
- **Required**: No

### `gameDef.announcements.[arrayelement]`
- **Description**: Announcements that are displayed to users in the 'Create Room' lobby
- **Type**: string
### `gameDef.automation`
- **Description**: Automation settings
- **Type**: object
- **Required**: No

### `gameDef.automation.postNewGameActionList`
- **Description**: Action list that is called right after a new game is created
- **Type**: actionList
- **Required**: No

### `gameDef.automation.postSitDownActionList`
- **Description**: Action list that is called right after a player sits down
- **Type**: actionList
- **Required**: No

### `gameDef.automation.postLoadActionList`
- **Description**: Action list that is called right after a deck is loaded
- **Type**: actionList
- **Required**: No

### `gameDef.automation.preLoadActionList`
- **Description**: Action list that is called right before a deck is loaded
- **Type**: actionList
- **Required**: No

### `gameDef.automation.gameRules`
- **Description**: Game rules
- **Type**: array
- **Required**: No

### `gameDef.automation.gameRules.[arrayelement]`
- **Description**: Game rules
- **Type**: object
### `gameDef.automation.gameRules.[arrayelement].type`
- **Description**: The type of rule
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"[\"trigger\", \"passive\"]"`

### `gameDef.automation.gameRules.[arrayelement].listenTo`
- **Description**: The path in the game state to listen to for changes
- **Type**: array
- **Required**: Yes

### `gameDef.automation.gameRules.[arrayelement].listenTo.[arrayelement]`
- **Description**: The path in the game state to listen to for changes
- **Type**: any
### `gameDef.automation.gameRules.[arrayelement].condition`
- **Description**: The condition that must be met for the rule to trigger
- **Type**: array
- **Required**: Yes

### `gameDef.automation.gameRules.[arrayelement].condition.[arrayelement]`
- **Description**: The condition that must be met for the rule to trigger
- **Type**: actionList
### `gameDef.automation.gameRules.[arrayelement].then`
- **Description**: (`trigger` type only) The action list to call when the rule triggers
- **Type**: actionList
- **Required**: No

### `gameDef.automation.gameRules.[arrayelement].onDo`
- **Description**: (`passive` type only) The action list to call when the condition is met
- **Type**: actionList
- **Required**: No

### `gameDef.automation.gameRules.[arrayelement].offDo`
- **Description**: (`passive` type only) The action list to call when the condition is no longer met
- **Type**: actionList
- **Required**: No

### `gameDef.automation.cards`
- **Description**: Card automation settings
- **Type**: object
- **Required**: No

### `gameDef.browse`
- **Description**: Settings for the browse group feature
- **Type**: object
- **Required**: Yes

### `gameDef.browse.filterPropertySideA`
- **Description**: The property to filter on (only side A is supported)
- **Type**: string
- **Required**: Yes

### `gameDef.browse.filterValuesSideA`
- **Description**: The values to filter on (only side A is supported)
- **Type**: array
- **Required**: Yes

### `gameDef.browse.filterValuesSideA.[arrayelement]`
- **Description**: The values to filter on (only side A is supported)
- **Type**: string
### `gameDef.browse.textPropertiesSideA`
- **Description**: The properties to search through when typing in the text box (only side A is supported)
- **Type**: array
- **Required**: Yes

### `gameDef.browse.textPropertiesSideA.[arrayelement]`
- **Description**: The properties to search through when typing in the text box (only side A is supported)
- **Type**: any
### `gameDef.cardBacks`
- **Description**: Card back settings
- **Type**: object
- **Required**: Yes

### `gameDef.cardMenu`
- **Description**: Settings for the card menu
- **Type**: object
- **Required**: No

### `gameDef.cardMenu.moveToGroupIds`
- **Description**: The group IDs to provide as options to move the card to
- **Type**: array
- **Required**: No

### `gameDef.cardMenu.moveToGroupIds.[arrayelement]`
- **Description**: The group IDs to provide as options to move the card to
- **Type**: string
### `gameDef.cardMenu.suppress`
- **Description**: The options to suppress in the card menu
- **Type**: array
- **Required**: No

### `gameDef.cardMenu.suppress.[arrayelement]`
- **Description**: The options to suppress in the card menu
- **Type**: string
### `gameDef.cardMenu.options`
- **Description**: Custom options to display in the card menu
- **Type**: array
- **Required**: No

### `gameDef.cardMenu.options.[arrayelement]`
- **Description**: Custom options to display in the card menu
- **Type**: object
### `gameDef.cardMenu.options.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

### `gameDef.cardMenu.options.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

### `gameDef.cardMenu.options.[arrayelement].showIf`
- **Description**: The condition that must be met for the option to be displayed
- **Type**: code
- **Required**: No

### `gameDef.cardProperties`
- **Description**: Card properties
- **Type**: object
- **Required**: No

### `gameDef.cardTypes`
- **Description**: Card types
- **Type**: object
- **Required**: Yes

### `gameDef.clearTableOptions`
- **Description**: Options for clearing the table
- **Type**: array
- **Required**: No

### `gameDef.clearTableOptions.[arrayelement]`
- **Description**: Options for clearing the table
- **Type**: object
### `gameDef.clearTableOptions.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

### `gameDef.clearTableOptions.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

### `gameDef.closeRoomOptions`
- **Description**: Options for closing the room
- **Type**: array
- **Required**: No

### `gameDef.closeRoomOptions.[arrayelement]`
- **Description**: Options for closing the room
- **Type**: object
### `gameDef.closeRoomOptions.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

### `gameDef.closeRoomOptions.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

### `gameDef.deckbuilder`
- **Description**: Settings for the deckbuilder
- **Type**: object
- **Required**: No

### `gameDef.deckbuilder.addButtons`
- **Description**: Buttons to add to the deckbuilder
- **Type**: array
- **Required**: No

### `gameDef.deckbuilder.addButtons.[arrayelement]`
- **Description**: Buttons to add to the deckbuilder
- **Type**: integer
### `gameDef.deckbuilder.colorKey`
- **Description**: The face property to use set the text color in the builder
- **Type**: string
- **Required**: No

### `gameDef.deckbuilder.colorValues`
- **Description**: List of hex color values to use to set the text color in the builder
- **Type**: object
- **Required**: No

### `gameDef.deckbuilder.columns`
- **Description**: The columns to display in the deckbuilder
- **Type**: array
- **Required**: No

### `gameDef.deckbuilder.columns.[arrayelement]`
- **Description**: The columns to display in the deckbuilder
- **Type**: object
### `gameDef.deckbuilder.columns.[arrayelement].propName`
- **Description**: The name of the face property to display
- **Type**: string
- **Required**: Yes

### `gameDef.deckbuilder.columns.[arrayelement].label`
- **Description**: The label to display for the column
- **Type**: label
- **Required**: Yes

### `gameDef.deckbuilder.spawnGroups`
- **Description**: The groups to allow the user to load cards into.
- **Type**: array
- **Required**: No

### `gameDef.deckbuilder.spawnGroups.[arrayelement]`
- **Description**: The groups to allow the user to load cards into.
- **Type**: object
### `gameDef.deckbuilder.spawnGroups.[arrayelement].loadGroupId`
- **Description**: The group ID
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.groups"`

### `gameDef.deckbuilder.spawnGroups.[arrayelement].label`
- **Description**: The label to display for the group
- **Type**: label
- **Required**: Yes

### `gameDef.deckMenu`
- **Description**: Settings for the pre-built deck menu
- **Type**: object
- **Required**: No

### `gameDef.deckMenu.subMenus`
- **Description**: Second-level menus to display in the deck menu
- **Type**: array
- **Required**: No

### `gameDef.deckMenu.subMenus.[arrayelement]`
- **Description**: Second-level menus to display in the deck menu
- **Type**: object
### `gameDef.deckMenu.subMenus.[arrayelement].label`
- **Description**: The label of the second-level menu
- **Type**: label
- **Required**: Yes

### `gameDef.deckMenu.subMenus.[arrayelement].subMenus`
- **Description**: Third-level menus to display in the second-level menu
- **Type**: array
- **Required**: No

### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement]`
- **Description**: Third-level menus to display in the second-level menu
- **Type**: object
### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].label`
- **Description**: The label of the third-level menu
- **Type**: label
- **Required**: Yes

### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].deckLists`
- **Description**: The deck lists to display in the third-level menu
- **Type**: array
- **Required**: Yes

### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].deckLists.[arrayelement]`
- **Description**: The deck lists to display in the third-level menu
- **Type**: object
### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].deckLists.[arrayelement].label`
- **Description**: The label of the deck list
- **Type**: label
- **Required**: Yes

### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].deckLists.[arrayelement].deckListId`
- **Description**: The ID of the deck list
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.preBuiltDecks"`

### `gameDef.deckMenu.subMenus.[arrayelement].deckLists`
- **Description**: The deck lists to display in the second-level menu
- **Type**: array
- **Required**: No

### `gameDef.deckMenu.subMenus.[arrayelement].deckLists.[arrayelement]`
- **Description**: The deck lists to display in the second-level menu
- **Type**: object
### `gameDef.deckMenu.subMenus.[arrayelement].deckLists.[arrayelement].label`
- **Description**: The label of the deck list
- **Type**: label
- **Required**: Yes

### `gameDef.deckMenu.subMenus.[arrayelement].deckLists.[arrayelement].deckListId`
- **Description**: The ID of the deck list
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.preBuiltDecks"`

### `gameDef.deckMenu.deckLists`
- **Description**: The deck lists to display in the first-level deck menu
- **Type**: array
- **Required**: No

### `gameDef.deckMenu.deckLists.[arrayelement]`
- **Description**: The deck lists to display in the first-level deck menu
- **Type**: object
### `gameDef.deckMenu.deckLists.[arrayelement].label`
- **Description**: The label of the deck list
- **Type**: label
- **Required**: Yes

### `gameDef.deckMenu.deckLists.[arrayelement].deckListId`
- **Description**: The ID of the deck list
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.preBuiltDecks"`

### `gameDef.defaultActions`
- **Description**: Default actions to perform when a card is tapped in touch mode. The conditions are checked in order, and the first one that is met is displayed.
- **Type**: array
- **Required**: No

### `gameDef.defaultActions.[arrayelement]`
- **Description**: Default actions to perform when a card is tapped in touch mode. The conditions are checked in order, and the first one that is met is displayed.
- **Type**: object
### `gameDef.defaultActions.[arrayelement].actionList`
- **Description**: The action list to call when the card is tapped
- **Type**: actionList
- **Required**: Yes

### `gameDef.defaultActions.[arrayelement].label`
- **Description**: The label of the action
- **Type**: label
- **Required**: Yes

### `gameDef.defaultActions.[arrayelement].condition`
- **Description**: The condition that must be met for the action to be displayed
- **Type**: actionList
- **Required**: Yes

### `gameDef.defaultActions.[arrayelement].position`
- **Description**: The position of the action in the menu bar
- **Type**: string
- **Required**: No
- **Allowed values**: `"[\"top\", \"bottom\"]"`

### `gameDef.faceProperties`
- **Description**: Card face properties
- **Type**: object
- **Required**: No

### `gameDef.functions`
- **Description**: Plugin-defined functions that can be called in any action list
- **Type**: object
- **Required**: No

### `gameDef.gameProperties`
- **Description**: Game properties
- **Type**: object
- **Required**: No

### `gameDef.groupMenu`
- **Description**: Settings for the group hamburger menu
- **Type**: object
- **Required**: No

### `gameDef.groupMenu.peekAtTopN`
- **Description**: The number of cards to peek at the top of the group
- **Type**: array
- **Required**: No

### `gameDef.groupMenu.peekAtTopN.[arrayelement]`
- **Description**: The number of cards to peek at the top of the group
- **Type**: integer
### `gameDef.groupMenu.moveToGroupIds`
- **Description**: The group IDs to provide as options to move the cards in the group to
- **Type**: array
- **Required**: No

### `gameDef.groupMenu.moveToGroupIds.[arrayelement]`
- **Description**: The group IDs to provide as options to move the cards in the group to
- **Type**: string
### `gameDef.groupMenu.suppress`
- **Description**: The options to suppress in the group menu
- **Type**: array
- **Required**: No

### `gameDef.groupMenu.suppress.[arrayelement]`
- **Description**: The options to suppress in the group menu
- **Type**: string
### `gameDef.groupMenu.options`
- **Description**: Custom options to display in the group menu
- **Type**: array
- **Required**: Yes

### `gameDef.groupMenu.options.[arrayelement]`
- **Description**: Custom options to display in the group menu
- **Type**: object
### `gameDef.groupMenu.options.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

### `gameDef.groupMenu.options.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

### `gameDef.groupTypes`
- **Description**: Group type difinitions. Any properties of a group type that are defined will be passed onto any groups that are given that type.
- **Type**: object
- **Required**: No

### `gameDef.groups`
- **Description**: Group definitions
- **Type**: object
- **Required**: Yes

### `gameDef.hotkeys`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.hotkeys.token`
- **Description**: Hotkeys for tokens
- **Type**: array
- **Required**: No

### `gameDef.hotkeys.token.[arrayelement]`
- **Description**: Hotkeys for tokens
- **Type**: object
### `gameDef.hotkeys.token.[arrayelement].key`
- **Description**: The key to press
- **Type**: string
- **Required**: Yes

### `gameDef.hotkeys.token.[arrayelement].tokenType`
- **Description**: The token type to spawn
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.tokens"`

### `gameDef.hotkeys.token.[arrayelement].label`
- **Description**: The label of the hotkey
- **Type**: label
- **Required**: Yes

### `gameDef.hotkeys.game`
- **Description**: Hotkeys for game actions
- **Type**: array
- **Required**: No

### `gameDef.hotkeys.game.[arrayelement]`
- **Description**: Hotkeys for game actions
- **Type**: object
### `gameDef.hotkeys.game.[arrayelement].key`
- **Description**: The key to press
- **Type**: string
- **Required**: Yes

### `gameDef.hotkeys.game.[arrayelement].actionList`
- **Description**: The action list to call when the key is pressed
- **Type**: actionList
- **Required**: Yes

### `gameDef.hotkeys.game.[arrayelement].label`
- **Description**: The label of the hotkey
- **Type**: label
- **Required**: Yes

### `gameDef.hotkeys.card`
- **Description**: Hotkeys for cards
- **Type**: array
- **Required**: No

### `gameDef.hotkeys.card.[arrayelement]`
- **Description**: Hotkeys for cards
- **Type**: object
### `gameDef.hotkeys.card.[arrayelement].key`
- **Description**: The key to press
- **Type**: string
- **Required**: Yes

### `gameDef.hotkeys.card.[arrayelement].actionList`
- **Description**: The action list to call when the key is pressed
- **Type**: actionList
- **Required**: Yes

### `gameDef.hotkeys.card.[arrayelement].label`
- **Description**: The label of the hotkey
- **Type**: label
- **Required**: Yes

### `gameDef.labels`
- **Description**: Labels used in the game
- **Type**: object
- **Required**: No

### `gameDef.layoutMenu`
- **Description**: Layout menu options
- **Type**: array
- **Required**: Yes

### `gameDef.layoutMenu.[arrayelement]`
- **Description**: Layout menu options
- **Type**: object
### `gameDef.layoutMenu.[arrayelement].label`
- **Description**: The label to display in the layout menu
- **Type**: label
- **Required**: Yes

### `gameDef.layoutMenu.[arrayelement].layoutId`
- **Description**: The ID of the layout
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.layouts"`

### `gameDef.layoutMenu.[arrayelement].numPlayers`
- **Description**: The number of players the layout supports
- **Type**: any
- **Required**: Yes

### `gameDef.layouts`
- **Description**: Layout definitions
- **Type**: object
- **Required**: Yes

### `gameDef.phases`
- **Description**: Phases of the game
- **Type**: object
- **Required**: No

### `gameDef.phaseOrder`
- **Description**: The order of the phases
- **Type**: array
- **Required**: No

### `gameDef.phaseOrder.[arrayelement]`
- **Description**: The order of the phases
- **Type**: string
### `gameDef.playerProperties`
- **Description**: Player properties
- **Type**: object
- **Required**: Yes

### `gameDef.pluginMenu`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.pluginMenu.options`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.pluginMenu.options.[arrayelement]`
- **Description**: 
- **Type**: object
### `gameDef.pluginMenu.options.[arrayelement].label`
- **Description**: 
- **Type**: label
- **Required**: Yes

### `gameDef.pluginMenu.options.[arrayelement].actionList`
- **Description**: 
- **Type**: actionList
- **Required**: Yes

### `gameDef.preBuiltDecks`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.preferences`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.preferences.game`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.preferences.game.[arrayelement]`
- **Description**: 
- **Type**: string
### `gameDef.preferences.player`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.preferences.player.[arrayelement]`
- **Description**: 
- **Type**: string
### `gameDef.prompts`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.saveGame`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.saveGame.metadata`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.spawnExistingCardModal`
- **Description**: 
- **Type**: object
- **Required**: Yes

### `gameDef.spawnExistingCardModal.columnProperties`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.spawnExistingCardModal.columnProperties.[arrayelement]`
- **Description**: 
- **Type**: string
### `gameDef.spawnExistingCardModal.loadGroupIds`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.spawnExistingCardModal.loadGroupIds.[arrayelement]`
- **Description**: 
- **Type**: string
### `gameDef.stepReminderRegex`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.stepReminderRegex.[arrayelement]`
- **Description**: 
- **Type**: object
### `gameDef.stepReminderRegex.[arrayelement].faceProperty`
- **Description**: 
- **Type**: string
- **Required**: Yes

### `gameDef.stepReminderRegex.[arrayelement].regex`
- **Description**: 
- **Type**: string
- **Required**: Yes

### `gameDef.stepReminderRegex.[arrayelement].stepId`
- **Description**: 
- **Type**: string
- **Required**: Yes

### `gameDef.steps`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.stepOrder`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.stepOrder.[arrayelement]`
- **Description**: 
- **Type**: string
### `gameDef.textBoxes`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.tokens`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.topBarCounters`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.topBarCounters.shared`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.topBarCounters.shared.[arrayelement]`
- **Description**: 
- **Type**: object
### `gameDef.topBarCounters.shared.[arrayelement].label`
- **Description**: 
- **Type**: label
- **Required**: Yes

### `gameDef.topBarCounters.shared.[arrayelement].imageUrl`
- **Description**: 
- **Type**: string
- **Required**: Yes

### `gameDef.topBarCounters.shared.[arrayelement].gameProperty`
- **Description**: 
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.gameProperties"`

### `gameDef.topBarCounters.player`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.topBarCounters.player.[arrayelement]`
- **Description**: 
- **Type**: object
### `gameDef.topBarCounters.player.[arrayelement].label`
- **Description**: 
- **Type**: label
- **Required**: Yes

### `gameDef.topBarCounters.player.[arrayelement].imageUrl`
- **Description**: 
- **Type**: string
- **Required**: Yes

### `gameDef.topBarCounters.player.[arrayelement].playerProperty`
- **Description**: 
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.playerProperties"`

### `gameDef.touchBar`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.touchBar.[arrayelement]`
- **Description**: 
- **Type**: array
### `gameDef.imageUrlPrefix`
- **Description**: The prefix to add to image URLs
- **Type**: object
- **Required**: No

