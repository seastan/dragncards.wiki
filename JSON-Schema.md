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

### `gameDef.browse.textPropertiesSideA`
- **Description**: The properties to search through when typing in the text box (only side A is supported)
- **Type**: array
- **Required**: Yes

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

### `gameDef.cardMenu.suppress`
- **Description**: The options to suppress in the card menu
- **Type**: array
- **Required**: No

### `gameDef.cardMenu.options`
- **Description**: Custom options to display in the card menu
- **Type**: array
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

### `gameDef.closeRoomOptions`
- **Description**: Options for closing the room
- **Type**: array
- **Required**: No

### `gameDef.deckbuilder`
- **Description**: Settings for the deckbuilder
- **Type**: object
- **Required**: No

### `gameDef.deckbuilder.addButtons`
- **Description**: Buttons to add to the deckbuilder
- **Type**: array
- **Required**: No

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

### `gameDef.deckbuilder.spawnGroups`
- **Description**: The groups to allow the user to load cards into.
- **Type**: array
- **Required**: No

### `gameDef.deckMenu`
- **Description**: Settings for the pre-built deck menu
- **Type**: object
- **Required**: No

### `gameDef.deckMenu.subMenus`
- **Description**: Second-level menus to display in the deck menu
- **Type**: array
- **Required**: No

### `gameDef.deckMenu.deckLists`
- **Description**: The deck lists to display in the first-level deck menu
- **Type**: array
- **Required**: No

### `gameDef.defaultActions`
- **Description**: Default actions to perform when a card is tapped in touch mode. The conditions are checked in order, and the first one that is met is displayed.
- **Type**: array
- **Required**: No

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

### `gameDef.groupMenu.moveToGroupIds`
- **Description**: The group IDs to provide as options to move the cards in the group to
- **Type**: array
- **Required**: No

### `gameDef.groupMenu.suppress`
- **Description**: The options to suppress in the group menu
- **Type**: array
- **Required**: No

### `gameDef.groupMenu.options`
- **Description**: Custom options to display in the group menu
- **Type**: array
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

### `gameDef.hotkeys.game`
- **Description**: Hotkeys for game actions
- **Type**: array
- **Required**: No

### `gameDef.hotkeys.card`
- **Description**: Hotkeys for cards
- **Type**: array
- **Required**: No

### `gameDef.labels`
- **Description**: Labels used in the game
- **Type**: object
- **Required**: No

### `gameDef.layoutMenu`
- **Description**: Layout menu options
- **Type**: array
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

### `gameDef.preferences.player`
- **Description**: 
- **Type**: array
- **Required**: No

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

### `gameDef.spawnExistingCardModal.loadGroupIds`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.stepReminderRegex`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.steps`
- **Description**: 
- **Type**: object
- **Required**: No

### `gameDef.stepOrder`
- **Description**: 
- **Type**: array
- **Required**: No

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

### `gameDef.topBarCounters.player`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.touchBar`
- **Description**: 
- **Type**: array
- **Required**: No

### `gameDef.imageUrlPrefix`
- **Description**: The prefix to add to image URLs
- **Type**: object
- **Required**: No

