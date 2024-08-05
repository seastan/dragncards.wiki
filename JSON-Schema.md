#### `gameDef`
- **Description**: The game definition schema
- **Type**: object

## _gameDef.pluginName_
#### `gameDef.pluginName`
- **Description**: The name of the plugin
- **Type**: string
- **Required**: Yes

## _gameDef.tutorialUrl_
#### `gameDef.tutorialUrl`
- **Description**: The URL of the tutorial
- **Type**: string
- **Required**: No

## _gameDef.minPlayers_
#### `gameDef.minPlayers`
- **Description**: The minimum number of players
- **Type**: integer
- **Required**: Yes

## _gameDef.maxPlayers_
#### `gameDef.maxPlayers`
- **Description**: The maximum number of players
- **Type**: integer
- **Required**: Yes

## _gameDef.backgroundUrl_
#### `gameDef.backgroundUrl`
- **Description**: The URL of the background image
- **Type**: string
- **Required**: No

## _gameDef.loadPreBuiltOnNewGame_
#### `gameDef.loadPreBuiltOnNewGame`
- **Description**: If set to true, it will open the pre-built deck menu when the game starts
- **Type**: boolean
- **Required**: No

## _gameDef.vacantSeatOnNewGame_
#### `gameDef.vacantSeatOnNewGame`
- **Description**: If set to true, the user that created the room for the game will not be automatically seated in the player1 seat.
- **Type**: boolean
- **Required**: No

## _gameDef.actionLists_
#### `gameDef.actionLists`
- **Description**: Predefined action lists that care called using hotkeys or clicking on buttons. The key is the actionListId.
- **Type**: object
- **Required**: No

#### `gameDef.actionLists`
- **Description**: Predefined action lists that care called using hotkeys or clicking on buttons. The key is the actionListId.
- **Type**: object

#### `gameDef.actionLists.[key]`
- **Description**: An action list
- **Type**: actionList

## _gameDef.announcements_
#### `gameDef.announcements`
- **Description**: List of announcements that are displayed to users in the 'Create Room' lobby
- **Type**: array
- **Required**: No

#### `gameDef.announcements.[arrayelement]`
- **Description**: A single announcement
- **Type**: string
#### `gameDef.announcements.[arrayelement]`
- **Description**: A single announcement
- **Type**: string

## _gameDef.automation_
#### `gameDef.automation`
- **Description**: Automation settings
- **Type**: object
- **Required**: No

#### `gameDef.automation`
- **Description**: Automation settings
- **Type**: object

#### `gameDef.automation.postNewGameActionList`
- **Description**: Action list that is called right after a new game is created
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.postSitDownActionList`
- **Description**: Action list that is called right after a player sits down
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.postLoadActionList`
- **Description**: Action list that is called right after a deck is loaded
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.preLoadActionList`
- **Description**: Action list that is called right before a deck is loaded
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.gameRules`
- **Description**: Game rules
- **Type**: array
- **Required**: No

#### `gameDef.automation.gameRules.[arrayelement]`
- **Description**: A rule that is triggered automatically by the game state
- **Type**: object
#### `gameDef.automation.gameRules.[arrayelement]`
- **Description**: A rule that is triggered automatically by the game state
- **Type**: object

#### `gameDef.automation.gameRules.[arrayelement].type`
- **Description**: The type of rule
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"[\"trigger\", \"passive\"]"`

#### `gameDef.automation.gameRules.[arrayelement].listenTo`
- **Description**: The paths in the game state to listen to for changes
- **Type**: array
- **Required**: Yes

#### `gameDef.automation.gameRules.[arrayelement].listenTo.[arrayelement]`
- **Description**: A path in the game state
- **Type**: any
#### `gameDef.automation.gameRules.[arrayelement].listenTo.[arrayelement]`
- **Description**: A path in the game state
- **Type**: any

#### `gameDef.automation.gameRules.[arrayelement].condition`
- **Description**: The condition that must be met for the rule to trigger
- **Type**: code
- **Required**: No

#### `gameDef.automation.gameRules.[arrayelement].then`
- **Description**: (`trigger` type only) The action list to call when the rule triggers
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.gameRules.[arrayelement].onDo`
- **Description**: (`passive` type only) The action list to call when the condition is met
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.gameRules.[arrayelement].offDo`
- **Description**: (`passive` type only) The action list to call when the condition is no longer met
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.cards`
- **Description**: Card automation settings. Each key is a databaseId corresponding to a card.
- **Type**: object
- **Required**: No

#### `gameDef.automation.cards`
- **Description**: Card automation settings. Each key is a databaseId corresponding to a card.
- **Type**: object

#### `gameDef.automation.cards.[key]`
- **Description**: Rules for a specific card
- **Type**: object

#### `gameDef.automation.cards.[key].ability`
- **Description**: The abilities of the card, which can be triggered manually by the player. The key is the side of the card corresponding to the ability, such as 'A' or 'B'.
- **Type**: object
- **Required**: No

#### `gameDef.automation.cards.[key].ability`
- **Description**: The abilities of the card, which can be triggered manually by the player. The key is the side of the card corresponding to the ability, such as 'A' or 'B'.
- **Type**: object

#### `gameDef.automation.cards.[key].ability.[key]`
- **Description**: An ability of the card's [key] side
- **Type**: actionList

#### `gameDef.automation.cards.[key].rules`
- **Description**: Rules that are triggered automatically by the card
- **Type**: array
- **Required**: No

#### `gameDef.automation.cards.[key].rules.[arrayelement]`
- **Description**: A rule that is triggered automatically by the card
- **Type**: object
#### `gameDef.automation.cards.[key].rules.[arrayelement]`
- **Description**: A rule that is triggered automatically by the card
- **Type**: object

#### `gameDef.automation.cards.[key].rules.[arrayelement].type`
- **Description**: The type of rule
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"[\"trigger\", \"passive\", \"entersPlay\", \"inPlay\"]"`

#### `gameDef.automation.cards.[key].rules.[arrayelement].listenTo`
- **Description**: The paths in the game state to listen to for changes
- **Type**: array
- **Required**: No

#### `gameDef.automation.cards.[key].rules.[arrayelement].listenTo.[arrayelement]`
- **Description**: A path in the game state
- **Type**: any
#### `gameDef.automation.cards.[key].rules.[arrayelement].listenTo.[arrayelement]`
- **Description**: A path in the game state
- **Type**: any

#### `gameDef.automation.cards.[key].rules.[arrayelement].condition`
- **Description**: The condition that must be met for the rule to trigger
- **Type**: code
- **Required**: No

#### `gameDef.automation.cards.[key].rules.[arrayelement].side`
- **Description**: The side of the card the rule belongs to
- **Type**: string
- **Required**: No

#### `gameDef.automation.cards.[key].rules.[arrayelement].then`
- **Description**: (`trigger` and `entersPlay` types only) The action list to call when the rule triggers
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.cards.[key].rules.[arrayelement].onDo`
- **Description**: (`passive` and `whileInPlay` types only) The action list to call when the condition is met
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.cards.[key].rules.[arrayelement].offDo`
- **Description**: (`passive` and `whileInPlay` types only) The action list to call when the condition is no longer met
- **Type**: actionList
- **Required**: No

## _gameDef.browse_
#### `gameDef.browse`
- **Description**: Settings for the browse group feature
- **Type**: object
- **Required**: Yes

#### `gameDef.browse`
- **Description**: Settings for the browse group feature
- **Type**: object

#### `gameDef.browse.filterPropertySideA`
- **Description**: The property to filter on (only side A is supported). Example: 'type'
- **Type**: string
- **Required**: Yes

#### `gameDef.browse.filterValuesSideA`
- **Description**: The predefined options of filterPropertySideA to filter on (only side A is supported). Example: ['Ally', 'Attachment', 'Enemy']
- **Type**: array
- **Required**: Yes

#### `gameDef.browse.filterValuesSideA.[arrayelement]`
- **Description**: A value of filterPropertySideA. Example: 'Ally'
- **Type**: string
#### `gameDef.browse.filterValuesSideA.[arrayelement]`
- **Description**: A value of filterPropertySideA. Example: 'Ally'
- **Type**: string

#### `gameDef.browse.textPropertiesSideA`
- **Description**: The properties to search through when typing in the text box (only side A is supported). Example: ['name', 'text', 'traits']
- **Type**: array
- **Required**: Yes

#### `gameDef.browse.textPropertiesSideA.[arrayelement]`
- **Description**: A property to search through. Example: 'name'
- **Type**: any
#### `gameDef.browse.textPropertiesSideA.[arrayelement]`
- **Description**: A property to search through. Example: 'name'
- **Type**: any

## _gameDef.cardBacks_
#### `gameDef.cardBacks`
- **Description**: Card back settings
- **Type**: object
- **Required**: Yes

#### `gameDef.cardBacks`
- **Description**: Card back settings
- **Type**: object

#### `gameDef.cardBacks.[key]`
- **Description**: A card back
- **Type**: object

#### `gameDef.cardBacks.[key].width`
- **Description**: The width of the card back
- **Type**: float
- **Required**: Yes

#### `gameDef.cardBacks.[key].height`
- **Description**: The height of the card back
- **Type**: float
- **Required**: Yes

#### `gameDef.cardBacks.[key].imageUrl`
- **Description**: The URL of the image to use as the card back
- **Type**: string
- **Required**: Yes

## _gameDef.cardMenu_
#### `gameDef.cardMenu`
- **Description**: Settings for the card menu
- **Type**: object
- **Required**: No

#### `gameDef.cardMenu`
- **Description**: Settings for the card menu
- **Type**: object

#### `gameDef.cardMenu.moveToGroupIds`
- **Description**: The group IDs to provide as options to move the card to
- **Type**: array
- **Required**: No

#### `gameDef.cardMenu.moveToGroupIds.[arrayelement]`
- **Description**: The group ID
- **Type**: string
#### `gameDef.cardMenu.moveToGroupIds.[arrayelement]`
- **Description**: The group ID
- **Type**: string

#### `gameDef.cardMenu.suppress`
- **Description**: The options to suppress in the card menu
- **Type**: array
- **Required**: No

#### `gameDef.cardMenu.suppress.[arrayelement]`
- **Description**: The option to suppress
- **Type**: string
#### `gameDef.cardMenu.suppress.[arrayelement]`
- **Description**: The option to suppress
- **Type**: string

#### `gameDef.cardMenu.options`
- **Description**: Custom options to display in the card menu
- **Type**: array
- **Required**: No

#### `gameDef.cardMenu.options.[arrayelement]`
- **Description**: A custom option to display in the card menu
- **Type**: object
#### `gameDef.cardMenu.options.[arrayelement]`
- **Description**: A custom option to display in the card menu
- **Type**: object

#### `gameDef.cardMenu.options.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

#### `gameDef.cardMenu.options.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

#### `gameDef.cardMenu.options.[arrayelement].showIf`
- **Description**: The condition that must be met for the option to be displayed
- **Type**: code
- **Required**: No

## _gameDef.cardProperties_
#### `gameDef.cardProperties`
- **Description**: Card properties
- **Type**: object
- **Required**: No

#### `gameDef.cardProperties`
- **Description**: Card properties
- **Type**: object

#### `gameDef.cardProperties.[key]`
- **Description**: A card property
- **Type**: object

#### `gameDef.cardProperties.[key].type`
- **Description**: The data type of the property
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"[\"boolean\", \"integer\", \"string\", \"float\"]"`

#### `gameDef.cardProperties.[key].default`
- **Description**: The default value of the property
- **Type**: any
- **Required**: Yes

## _gameDef.cardTypes_
#### `gameDef.cardTypes`
- **Description**: Card types. The key is the name of the card type.
- **Type**: object
- **Required**: Yes

#### `gameDef.cardTypes`
- **Description**: Card types. The key is the name of the card type.
- **Type**: object

#### `gameDef.cardTypes.[key]`
- **Description**: Details of the card type
- **Type**: object

#### `gameDef.cardTypes.[key].width`
- **Description**: The width of the card
- **Type**: float
- **Required**: Yes

#### `gameDef.cardTypes.[key].height`
- **Description**: The height of the card
- **Type**: float
- **Required**: Yes

#### `gameDef.cardTypes.[key].tokens`
- **Description**: The list of tokenIds that can be placed on the card
- **Type**: array
- **Required**: No

#### `gameDef.cardTypes.[key].tokens.[arrayelement]`
- **Description**: A tokenId that can be placed on the card
- **Type**: string
#### `gameDef.cardTypes.[key].tokens.[arrayelement]`
- **Description**: A tokenId that can be placed on the card
- **Type**: string

#### `gameDef.cardTypes.[key].zoomFactor`
- **Description**: The scale factor of the card type
- **Type**: float
- **Required**: No

#### `gameDef.cardTypes.[key].canOnlyAttachToTypes`
- **Description**: List of card types that this card type can only attach to
- **Type**: array
- **Required**: No

#### `gameDef.cardTypes.[key].canOnlyAttachToTypes.[arrayelement]`
- **Description**: A card type that this card type can only attach to
- **Type**: string
#### `gameDef.cardTypes.[key].canOnlyAttachToTypes.[arrayelement]`
- **Description**: A card type that this card type can only attach to
- **Type**: string

#### `gameDef.cardTypes.[key].canOnlyHaveAttachmentsOfTypes`
- **Description**: List of card types that this card type can only have as attachments
- **Type**: array
- **Required**: No

#### `gameDef.cardTypes.[key].canOnlyHaveAttachmentsOfTypes.[arrayelement]`
- **Description**: A card type that this card type can only have as attachments
- **Type**: string
#### `gameDef.cardTypes.[key].canOnlyHaveAttachmentsOfTypes.[arrayelement]`
- **Description**: A card type that this card type can only have as attachments
- **Type**: string

## _gameDef.clearTableOptions_
#### `gameDef.clearTableOptions`
- **Description**: Options for clearing the table
- **Type**: array
- **Required**: No

#### `gameDef.clearTableOptions.[arrayelement]`
- **Description**: A clear table option
- **Type**: object
#### `gameDef.clearTableOptions.[arrayelement]`
- **Description**: A clear table option
- **Type**: object

#### `gameDef.clearTableOptions.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

#### `gameDef.clearTableOptions.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## _gameDef.closeRoomOptions_
#### `gameDef.closeRoomOptions`
- **Description**: Options for closing the room
- **Type**: array
- **Required**: No

#### `gameDef.closeRoomOptions.[arrayelement]`
- **Description**: The label of the option
- **Type**: object
#### `gameDef.closeRoomOptions.[arrayelement]`
- **Description**: The label of the option
- **Type**: object

#### `gameDef.closeRoomOptions.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

#### `gameDef.closeRoomOptions.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## _gameDef.deckbuilder_
#### `gameDef.deckbuilder`
- **Description**: Settings for the deckbuilder
- **Type**: object
- **Required**: No

#### `gameDef.deckbuilder`
- **Description**: Settings for the deckbuilder
- **Type**: object

#### `gameDef.deckbuilder.addButtons`
- **Description**: List of increment/decrement button values to add to the deckbuilder. Example: [1, 2, 3]
- **Type**: array
- **Required**: No

#### `gameDef.deckbuilder.addButtons.[arrayelement]`
- **Description**: An increment/decrement button values to add to the deckbuilder
- **Type**: integer
#### `gameDef.deckbuilder.addButtons.[arrayelement]`
- **Description**: An increment/decrement button values to add to the deckbuilder
- **Type**: integer

#### `gameDef.deckbuilder.colorKey`
- **Description**: The face property to use set the text color in the builder
- **Type**: string
- **Required**: No

#### `gameDef.deckbuilder.colorValues`
- **Description**: List of hex color values to use to set the text color in the builder
- **Type**: object
- **Required**: No

#### `gameDef.deckbuilder.colorValues`
- **Description**: List of hex color values to use to set the text color in the builder
- **Type**: object

#### `gameDef.deckbuilder.colorValues.[key]`
- **Description**: A hex color value to use to set the text color in the builder
- **Type**: string

#### `gameDef.deckbuilder.columns`
- **Description**: The columns to display in the deckbuilder
- **Type**: array
- **Required**: No

#### `gameDef.deckbuilder.columns.[arrayelement]`
- **Description**: A column to display in the deckbuilder
- **Type**: object
#### `gameDef.deckbuilder.columns.[arrayelement]`
- **Description**: A column to display in the deckbuilder
- **Type**: object

#### `gameDef.deckbuilder.columns.[arrayelement].propName`
- **Description**: The name of the face property to display
- **Type**: string
- **Required**: Yes

#### `gameDef.deckbuilder.columns.[arrayelement].label`
- **Description**: The label to display for the column
- **Type**: label
- **Required**: Yes

#### `gameDef.deckbuilder.spawnGroups`
- **Description**: List of groupIds to allow the user to load cards into.
- **Type**: array
- **Required**: No

#### `gameDef.deckbuilder.spawnGroups.[arrayelement]`
- **Description**: groupId to allow the user to load cards into
- **Type**: object
#### `gameDef.deckbuilder.spawnGroups.[arrayelement]`
- **Description**: groupId to allow the user to load cards into
- **Type**: object

#### `gameDef.deckbuilder.spawnGroups.[arrayelement].loadGroupId`
- **Description**: The group ID
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.groups"`

#### `gameDef.deckbuilder.spawnGroups.[arrayelement].label`
- **Description**: The label to display for the group
- **Type**: label
- **Required**: Yes

## _gameDef.deckMenu_
#### `gameDef.deckMenu`
- **Description**: Settings for the pre-built deck menu
- **Type**: object
- **Required**: No

#### `gameDef.deckMenu`
- **Description**: Settings for the pre-built deck menu
- **Type**: object

#### `gameDef.deckMenu.subMenus`
- **Description**: Second-level menus to display in the deck menu
- **Type**: array
- **Required**: No

#### `gameDef.deckMenu.subMenus.[arrayelement]`
- **Description**: Second-level menu option
- **Type**: object
#### `gameDef.deckMenu.subMenus.[arrayelement]`
- **Description**: Second-level menu option
- **Type**: object

#### `gameDef.deckMenu.subMenus.[arrayelement].label`
- **Description**: The label of the second-level menu
- **Type**: label
- **Required**: Yes

#### `gameDef.deckMenu.subMenus.[arrayelement].subMenus`
- **Description**: Third-level menus to display in the second-level menu
- **Type**: array
- **Required**: No

#### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement]`
- **Description**: Third-level menu option
- **Type**: object
#### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement]`
- **Description**: Third-level menu option
- **Type**: object

#### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].label`
- **Description**: The label of the third-level menu
- **Type**: label
- **Required**: Yes

#### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].deckLists`
- **Description**: The deck lists to display in the third-level menu
- **Type**: array
- **Required**: Yes

#### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].deckLists.[arrayelement]`
- **Description**: A deck list to display in the third-level menu
- **Type**: object
#### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].deckLists.[arrayelement]`
- **Description**: A deck list to display in the third-level menu
- **Type**: object

#### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].deckLists.[arrayelement].label`
- **Description**: The label of the deck list
- **Type**: label
- **Required**: Yes

#### `gameDef.deckMenu.subMenus.[arrayelement].subMenus.[arrayelement].deckLists.[arrayelement].deckListId`
- **Description**: The ID of the deck list
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.preBuiltDecks"`

#### `gameDef.deckMenu.subMenus.[arrayelement].deckLists`
- **Description**: The deck lists to display in the second-level menu
- **Type**: array
- **Required**: No

#### `gameDef.deckMenu.subMenus.[arrayelement].deckLists.[arrayelement]`
- **Description**: A deck list to display in the second-level menu
- **Type**: object
#### `gameDef.deckMenu.subMenus.[arrayelement].deckLists.[arrayelement]`
- **Description**: A deck list to display in the second-level menu
- **Type**: object

#### `gameDef.deckMenu.subMenus.[arrayelement].deckLists.[arrayelement].label`
- **Description**: The label of the deck list
- **Type**: label
- **Required**: Yes

#### `gameDef.deckMenu.subMenus.[arrayelement].deckLists.[arrayelement].deckListId`
- **Description**: The ID of the deck list
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.preBuiltDecks"`

#### `gameDef.deckMenu.deckLists`
- **Description**: The deck lists to display in the first-level deck menu
- **Type**: array
- **Required**: No

#### `gameDef.deckMenu.deckLists.[arrayelement]`
- **Description**: A deck list to display in the first-level deck menu
- **Type**: object
#### `gameDef.deckMenu.deckLists.[arrayelement]`
- **Description**: A deck list to display in the first-level deck menu
- **Type**: object

#### `gameDef.deckMenu.deckLists.[arrayelement].label`
- **Description**: The label of the deck list
- **Type**: label
- **Required**: Yes

#### `gameDef.deckMenu.deckLists.[arrayelement].deckListId`
- **Description**: The ID of the deck list
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.preBuiltDecks"`

## _gameDef.defaultActions_
#### `gameDef.defaultActions`
- **Description**: Default actions to perform when a card is tapped in touch mode. The conditions are checked in order, and the first one that is met is displayed.
- **Type**: array
- **Required**: No

#### `gameDef.defaultActions.[arrayelement]`
- **Description**: A default action
- **Type**: object
#### `gameDef.defaultActions.[arrayelement]`
- **Description**: A default action
- **Type**: object

#### `gameDef.defaultActions.[arrayelement].actionList`
- **Description**: The action list to call when the card is tapped
- **Type**: actionList
- **Required**: Yes

#### `gameDef.defaultActions.[arrayelement].label`
- **Description**: The label of the action
- **Type**: label
- **Required**: Yes

#### `gameDef.defaultActions.[arrayelement].condition`
- **Description**: The condition that must be met for the action to be displayed
- **Type**: actionList
- **Required**: Yes

#### `gameDef.defaultActions.[arrayelement].position`
- **Description**: The position of the action in the menu bar
- **Type**: string
- **Required**: No
- **Allowed values**: `"[\"top\", \"bottom\"]"`

## _gameDef.faceProperties_
#### `gameDef.faceProperties`
- **Description**: Card face properties
- **Type**: object
- **Required**: No

#### `gameDef.faceProperties`
- **Description**: Card face properties
- **Type**: object

#### `gameDef.faceProperties.[key]`
- **Description**: A card face property. The key is the face property name.
- **Type**: object

#### `gameDef.faceProperties.[key].type`
- **Description**: The data type of the property
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"[\"boolean\", \"integer\", \"string\", \"float\"]"`

#### `gameDef.faceProperties.[key].default`
- **Description**: The default value of the property
- **Type**: selfType
- **Required**: Yes

## _gameDef.functions_
#### `gameDef.functions`
- **Description**: Plugin-defined functions that can be called in any action list. The key is the function name, for example 'SHUFFLE_PLAYER_I_DECK'.
- **Type**: object
- **Required**: No

#### `gameDef.functions`
- **Description**: Plugin-defined functions that can be called in any action list. The key is the function name, for example 'SHUFFLE_PLAYER_I_DECK'.
- **Type**: object

#### `gameDef.functions.[key]`
- **Description**: A plugin-defined function
- **Type**: object

#### `gameDef.functions.[key].args`
- **Description**: The arguments of the function. Example: ['$PLAYER_I']
- **Type**: any
- **Required**: No

#### `gameDef.functions.[key].code`
- **Description**: The DragnLang code to execute. Example: ['SHUFFLE_GROUP', '{{$PLAYER_I}}Deck']
- **Type**: code
- **Required**: Yes

## _gameDef.gameProperties_
#### `gameDef.gameProperties`
- **Description**: Game properties
- **Type**: object
- **Required**: No

#### `gameDef.gameProperties`
- **Description**: Game properties
- **Type**: object

#### `gameDef.gameProperties.[key]`
- **Description**: A game property
- **Type**: object

#### `gameDef.gameProperties.[key].label`
- **Description**: The label of the property
- **Type**: label
- **Required**: No

#### `gameDef.gameProperties.[key].type`
- **Description**: The data type of the property
- **Type**: string
- **Required**: Yes

#### `gameDef.gameProperties.[key].default`
- **Description**: The default value of the property
- **Type**: selfType
- **Required**: Yes

#### `gameDef.gameProperties.[key].min`
- **Description**: The minimum value of the property
- **Type**: selfType
- **Required**: No

#### `gameDef.gameProperties.[key].max`
- **Description**: The maximum value of the property
- **Type**: selfType
- **Required**: No

#### `gameDef.gameProperties.[key].options`
- **Description**: If the type is 'option', these are the options to choose from
- **Type**: array
- **Required**: No

#### `gameDef.gameProperties.[key].options.[arrayelement]`
- **Description**: An option to choose from
- **Type**: object
#### `gameDef.gameProperties.[key].options.[arrayelement]`
- **Description**: An option to choose from
- **Type**: object

#### `gameDef.gameProperties.[key].options.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

#### `gameDef.gameProperties.[key].options.[arrayelement].id`
- **Description**: The ID of the option, which the game property will be set to when selected
- **Type**: string
- **Required**: Yes

## _gameDef.groupMenu_
#### `gameDef.groupMenu`
- **Description**: Settings for the group hamburger menu
- **Type**: object
- **Required**: No

#### `gameDef.groupMenu`
- **Description**: Settings for the group hamburger menu
- **Type**: object

#### `gameDef.groupMenu.peekAtTopN`
- **Description**: List of options for the number of cards to peek at the top of the group. Example: [5, 10]
- **Type**: array
- **Required**: No

#### `gameDef.groupMenu.peekAtTopN.[arrayelement]`
- **Description**: The number of cards to peek at the top of the group
- **Type**: integer
#### `gameDef.groupMenu.peekAtTopN.[arrayelement]`
- **Description**: The number of cards to peek at the top of the group
- **Type**: integer

#### `gameDef.groupMenu.moveToGroupIds`
- **Description**: The group IDs to provide as options to move the cards in the group to
- **Type**: array
- **Required**: No

#### `gameDef.groupMenu.moveToGroupIds.[arrayelement]`
- **Description**: The group ID
- **Type**: string
#### `gameDef.groupMenu.moveToGroupIds.[arrayelement]`
- **Description**: The group ID
- **Type**: string

#### `gameDef.groupMenu.suppress`
- **Description**: List of options to suppress in the group menu
- **Type**: array
- **Required**: No

#### `gameDef.groupMenu.suppress.[arrayelement]`
- **Description**: The option to suppress
- **Type**: string
#### `gameDef.groupMenu.suppress.[arrayelement]`
- **Description**: The option to suppress
- **Type**: string

#### `gameDef.groupMenu.options`
- **Description**: Custom options to display in the group menu
- **Type**: array
- **Required**: Yes

#### `gameDef.groupMenu.options.[arrayelement]`
- **Description**: A custom option to display in the group menu
- **Type**: object
#### `gameDef.groupMenu.options.[arrayelement]`
- **Description**: A custom option to display in the group menu
- **Type**: object

#### `gameDef.groupMenu.options.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

#### `gameDef.groupMenu.options.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## _gameDef.groupTypes_
#### `gameDef.groupTypes`
- **Description**: Group type definitions. Any properties of a group type that are defined will be passed onto any groups that are given that type.
- **Type**: object
- **Required**: No

#### `gameDef.groupTypes`
- **Description**: Group type definitions. Any properties of a group type that are defined will be passed onto any groups that are given that type.
- **Type**: object

#### `gameDef.groupTypes.[key]`
- **Description**: A group type
- **Type**: object

#### `gameDef.groupTypes.[key].label`
- **Description**: The label of the group type
- **Type**: label
- **Required**: No

#### `gameDef.groupTypes.[key].tableLabel`
- **Description**: The label of the group type in the table
- **Type**: label
- **Required**: No

#### `gameDef.groupTypes.[key].canHaveAttachments`
- **Description**: Whether the group can have attachments
- **Type**: boolean
- **Required**: No

#### `gameDef.groupTypes.[key].shuffleOnLoad`
- **Description**: Whether the group should be shuffled when loaded
- **Type**: boolean
- **Required**: No

#### `gameDef.groupTypes.[key].onCardEnter`
- **Description**: Properties to apply to a card when it enters the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object
- **Required**: No

#### `gameDef.groupTypes.[key].onCardEnter`
- **Description**: Properties to apply to a card when it enters the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object

#### `gameDef.groupTypes.[key].onCardEnter.[key]`
- **Description**: The value to apply to the card's [key] property
- **Type**: any

#### `gameDef.groupTypes.[key].onCardLeave`
- **Description**: Properties to apply to a card when it leaves the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object
- **Required**: No

#### `gameDef.groupTypes.[key].onCardLeave`
- **Description**: Properties to apply to a card when it leaves the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object

#### `gameDef.groupTypes.[key].onCardLeave.[key]`
- **Description**: The value to apply to the card's [key] property
- **Type**: any

#### `gameDef.groupTypes.[key].menuOptions`
- **Description**: Options to display in the group hamburger menu
- **Type**: array
- **Required**: No

#### `gameDef.groupTypes.[key].menuOptions.[arrayelement]`
- **Description**: A menu option to display in the group hamburger menu
- **Type**: object
#### `gameDef.groupTypes.[key].menuOptions.[arrayelement]`
- **Description**: A menu option to display in the group hamburger menu
- **Type**: object

#### `gameDef.groupTypes.[key].menuOptions.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

#### `gameDef.groupTypes.[key].menuOptions.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## _gameDef.groups_
#### `gameDef.groups`
- **Description**: Group definitions
- **Type**: object
- **Required**: Yes

#### `gameDef.groups`
- **Description**: Group definitions
- **Type**: object

#### `gameDef.groups.[key]`
- **Description**: Definition of a group
- **Type**: object

#### `gameDef.groups.[key].groupType`
- **Description**: The type of the group
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.groupTypes"`

#### `gameDef.groups.[key].label`
- **Description**: The label of the group
- **Type**: label
- **Required**: Yes

#### `gameDef.groups.[key].tableLabel`
- **Description**: The label of the group in the table
- **Type**: label
- **Required**: No

#### `gameDef.groups.[key].canHaveAttachments`
- **Description**: Whether the group can have attachments
- **Type**: boolean
- **Required**: No

#### `gameDef.groups.[key].shuffleOnLoad`
- **Description**: Whether the group should be shuffled when loaded
- **Type**: boolean
- **Required**: No

#### `gameDef.groups.[key].onCardEnter`
- **Description**: Properties to apply to a card when it enters the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object
- **Required**: No

#### `gameDef.groups.[key].onCardEnter`
- **Description**: Properties to apply to a card when it enters the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object

#### `gameDef.groups.[key].onCardEnter.[key]`
- **Description**: The value to apply to the card's [key] property
- **Type**: any

#### `gameDef.groups.[key].onCardLeave`
- **Description**: Properties to apply to a card when it leaves the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object
- **Required**: No

#### `gameDef.groups.[key].onCardLeave`
- **Description**: Properties to apply to a card when it leaves the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object

#### `gameDef.groups.[key].onCardLeave.[key]`
- **Description**: The value to apply to the card's [key] property
- **Type**: any

#### `gameDef.groups.[key].menuOptions`
- **Description**: Options to display in the group hamburger menu
- **Type**: array
- **Required**: No

#### `gameDef.groups.[key].menuOptions.[arrayelement]`
- **Description**: A menu option to display in the group hamburger menu
- **Type**: object
#### `gameDef.groups.[key].menuOptions.[arrayelement]`
- **Description**: A menu option to display in the group hamburger menu
- **Type**: object

#### `gameDef.groups.[key].menuOptions.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

#### `gameDef.groups.[key].menuOptions.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## _gameDef.hotkeys_
#### `gameDef.hotkeys`
- **Description**: 
- **Type**: object
- **Required**: No

#### `gameDef.hotkeys`
- **Description**: undefined
- **Type**: object

#### `gameDef.hotkeys.token`
- **Description**: List of hotkeys for tokens
- **Type**: array
- **Required**: No

#### `gameDef.hotkeys.token.[arrayelement]`
- **Description**: A hotkey for a token
- **Type**: object
#### `gameDef.hotkeys.token.[arrayelement]`
- **Description**: A hotkey for a token
- **Type**: object

#### `gameDef.hotkeys.token.[arrayelement].key`
- **Description**: The key to press
- **Type**: string
- **Required**: Yes

#### `gameDef.hotkeys.token.[arrayelement].tokenType`
- **Description**: The token type to spawn
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.tokens"`

#### `gameDef.hotkeys.token.[arrayelement].label`
- **Description**: The label of the hotkey
- **Type**: label
- **Required**: Yes

#### `gameDef.hotkeys.game`
- **Description**: List of hotkeys for game actions
- **Type**: array
- **Required**: No

#### `gameDef.hotkeys.game.[arrayelement]`
- **Description**: A hotkey for a game action
- **Type**: object
#### `gameDef.hotkeys.game.[arrayelement]`
- **Description**: A hotkey for a game action
- **Type**: object

#### `gameDef.hotkeys.game.[arrayelement].key`
- **Description**: The key to press
- **Type**: string
- **Required**: Yes

#### `gameDef.hotkeys.game.[arrayelement].actionList`
- **Description**: The action list to call when the key is pressed
- **Type**: actionList
- **Required**: Yes

#### `gameDef.hotkeys.game.[arrayelement].label`
- **Description**: The label of the hotkey
- **Type**: label
- **Required**: Yes

#### `gameDef.hotkeys.card`
- **Description**: Hotkeys for cards
- **Type**: array
- **Required**: No

#### `gameDef.hotkeys.card.[arrayelement]`
- **Description**: A hotkey for a card
- **Type**: object
#### `gameDef.hotkeys.card.[arrayelement]`
- **Description**: A hotkey for a card
- **Type**: object

#### `gameDef.hotkeys.card.[arrayelement].key`
- **Description**: The key to press
- **Type**: string
- **Required**: Yes

#### `gameDef.hotkeys.card.[arrayelement].actionList`
- **Description**: The action list to call when the key is pressed
- **Type**: actionList
- **Required**: Yes

#### `gameDef.hotkeys.card.[arrayelement].label`
- **Description**: The label of the hotkey
- **Type**: label
- **Required**: Yes

## _gameDef.labels_
#### `gameDef.labels`
- **Description**: Labels used in the game. The [key] is the labelId, and it can be used for any label in the gameDef by referencing it via `id:labelId`. This is optional, and mainly used for localization. For example, if you have some button with the label 'Draw Card', you can instead define a label `drawCard: {'English': 'Draw Card', 'Spanish': 'Robar Carta'}` and then use `id:drawCard` as the label for the button.
- **Type**: object
- **Required**: No

#### `gameDef.labels`
- **Description**: Labels used in the game. The [key] is the labelId, and it can be used for any label in the gameDef by referencing it via `id:labelId`. This is optional, and mainly used for localization. For example, if you have some button with the label 'Draw Card', you can instead define a label `drawCard: {'English': 'Draw Card', 'Spanish': 'Robar Carta'}` and then use `id:drawCard` as the label for the button.
- **Type**: object

#### `gameDef.labels.[key]`
- **Description**: undefined
- **Type**: object

## _gameDef.layoutMenu_
#### `gameDef.layoutMenu`
- **Description**: Layout menu options
- **Type**: array
- **Required**: Yes

#### `gameDef.layoutMenu.[arrayelement]`
- **Description**: A layout menu option
- **Type**: object
#### `gameDef.layoutMenu.[arrayelement]`
- **Description**: A layout menu option
- **Type**: object

#### `gameDef.layoutMenu.[arrayelement].label`
- **Description**: The label to display in the layout menu
- **Type**: label
- **Required**: Yes

#### `gameDef.layoutMenu.[arrayelement].layoutId`
- **Description**: The ID of the layout
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.layouts"`

#### `gameDef.layoutMenu.[arrayelement].numPlayers`
- **Description**: The number of players the layout supports
- **Type**: any
- **Required**: Yes

## _gameDef.layouts_
#### `gameDef.layouts`
- **Description**: Layout definitions
- **Type**: object
- **Required**: Yes

#### `gameDef.layouts`
- **Description**: Layout definitions
- **Type**: object

#### `gameDef.layouts.[key]`
- **Description**: Definition of a layout
- **Type**: object

#### `gameDef.layouts.[key].postSetActionList`
- **Description**: The action list to call after the layout is set
- **Type**: actionList
- **Required**: No

#### `gameDef.layouts.[key].cardSize`
- **Description**: The size of the cards in the layout
- **Type**: float
- **Required**: Yes

#### `gameDef.layouts.[key].rowSpacing`
- **Description**: The spacing between rows in the layout
- **Type**: float
- **Required**: Yes

#### `gameDef.layouts.[key].chat`
- **Description**: Chat settings
- **Type**: object
- **Required**: Yes

#### `gameDef.layouts.[key].chat`
- **Description**: Chat settings
- **Type**: object

#### `gameDef.layouts.[key].chat.left`
- **Description**: The left position of the chat
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].chat.top`
- **Description**: The top position of the chat
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].chat.width`
- **Description**: The width of the chat
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].chat.height`
- **Description**: The height of the chat
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].regions`
- **Description**: Regions in the layout
- **Type**: object
- **Required**: Yes

#### `gameDef.layouts.[key].regions`
- **Description**: Regions in the layout
- **Type**: object

#### `gameDef.layouts.[key].regions.[key]`
- **Description**: A region in the layout
- **Type**: object

#### `gameDef.layouts.[key].regions.[key].groupId`
- **Description**: The group ID
- **Type**: groupId
- **Required**: Yes

#### `gameDef.layouts.[key].regions.[key].type`
- **Description**: The type of the region
- **Type**: string
- **Required**: Yes

#### `gameDef.layouts.[key].regions.[key].direction`
- **Description**: The direction of the region
- **Type**: string
- **Required**: No

#### `gameDef.layouts.[key].regions.[key].left`
- **Description**: The left position of the region
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].regions.[key].top`
- **Description**: The top position of the region
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].regions.[key].width`
- **Description**: The width of the region
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].regions.[key].height`
- **Description**: The height of the region
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].regions.[key].style`
- **Description**: The style of the region, in the form of a CSS object. Example: {'background-color': 'red'}
- **Type**: object
- **Required**: No

#### `gameDef.layouts.[key].regions.[key].style`
- **Description**: The style of the region, in the form of a CSS object. Example: {'background-color': 'red'}
- **Type**: object

#### `gameDef.layouts.[key].regions.[key].style.[key]`
- **Description**: A CSS style property
- **Type**: string

#### `gameDef.layouts.[key].regions.[key].layerIndex`
- **Description**: The layer index of the region. Higher index regions are drawn on top of lower index regions.
- **Type**: integer
- **Required**: No

#### `gameDef.layouts.[key].regions.[key].hideTitle`
- **Description**: Whether to hide the title of the region
- **Type**: boolean
- **Required**: No

#### `gameDef.layouts.[key].regions.[key].showMenu`
- **Description**: Whether to show the hamburger menu for the region
- **Type**: boolean
- **Required**: No

#### `gameDef.layouts.[key].regions.[key].visible`
- **Description**: Whether the region is visible
- **Type**: boolean
- **Required**: No

#### `gameDef.layouts.[key].regions.[key].cardSizeFactor`
- **Description**: The scale factor of the card size in the region
- **Type**: float
- **Required**: No

#### `gameDef.layouts.[key].regions.[key].disableDroppableAttachments`
- **Description**: Whether to disable dropping attachments on cards in the region
- **Type**: boolean
- **Required**: No

#### `gameDef.layouts.[key].tableButtons`
- **Description**: Buttons to display on the table. The [key] is the buttonId.
- **Type**: object
- **Required**: No

#### `gameDef.layouts.[key].tableButtons`
- **Description**: Buttons to display on the table. The [key] is the buttonId.
- **Type**: object

#### `gameDef.layouts.[key].tableButtons.[key]`
- **Description**: A button to display on the table
- **Type**: object

#### `gameDef.layouts.[key].tableButtons.[key].actionList`
- **Description**: The action list to call when the button is clicked
- **Type**: actionList
- **Required**: Yes

#### `gameDef.layouts.[key].tableButtons.[key].label`
- **Description**: The label of the button
- **Type**: label
- **Required**: Yes

#### `gameDef.layouts.[key].tableButtons.[key].left`
- **Description**: The left position of the button
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].tableButtons.[key].top`
- **Description**: The top position of the button
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].tableButtons.[key].width`
- **Description**: The width of the button
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].tableButtons.[key].height`
- **Description**: The height of the button
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].textBoxes`
- **Description**: Text boxes to display on the table. The [key] is the textBoxId.
- **Type**: object
- **Required**: No

#### `gameDef.layouts.[key].textBoxes`
- **Description**: Text boxes to display on the table. The [key] is the textBoxId.
- **Type**: object

#### `gameDef.layouts.[key].textBoxes.[key]`
- **Description**: A text box to display on the table
- **Type**: object

#### `gameDef.layouts.[key].textBoxes.[key].left`
- **Description**: The left position of the text box
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].textBoxes.[key].top`
- **Description**: The top position of the text box
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].textBoxes.[key].width`
- **Description**: The width of the text box
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].textBoxes.[key].height`
- **Description**: The height of the text box
- **Type**: any
- **Required**: Yes

#### `gameDef.layouts.[key].textBoxes.[key].visible`
- **Description**: Whether the text box is visible
- **Type**: boolean
- **Required**: No

## _gameDef.phases_
#### `gameDef.phases`
- **Description**: Phases of the game. The [key] is the phaseId.
- **Type**: object
- **Required**: No

#### `gameDef.phases`
- **Description**: Phases of the game. The [key] is the phaseId.
- **Type**: object

#### `gameDef.phases.[key]`
- **Description**: A phase of the game
- **Type**: object

#### `gameDef.phases.[key].label`
- **Description**: The label of the phase
- **Type**: label
- **Required**: Yes

#### `gameDef.phases.[key].height`
- **Description**: The screen height of the phase label
- **Type**: string
- **Required**: Yes

## _gameDef.phaseOrder_
#### `gameDef.phaseOrder`
- **Description**: List of phaseIds in the order they should be displayed
- **Type**: array
- **Required**: No

#### `gameDef.phaseOrder.[arrayelement]`
- **Description**: The phaseId
- **Type**: string
#### `gameDef.phaseOrder.[arrayelement]`
- **Description**: The phaseId
- **Type**: string

## _gameDef.playerProperties_
#### `gameDef.playerProperties`
- **Description**: Player properties. The [key] is the player property name.
- **Type**: object
- **Required**: Yes

#### `gameDef.playerProperties`
- **Description**: Player properties. The [key] is the player property name.
- **Type**: object

#### `gameDef.playerProperties.[key]`
- **Description**: A player property
- **Type**: object

#### `gameDef.playerProperties.[key].label`
- **Description**: The label of the property
- **Type**: label
- **Required**: No

#### `gameDef.playerProperties.[key].type`
- **Description**: The data type of the property
- **Type**: string
- **Required**: Yes

#### `gameDef.playerProperties.[key].default`
- **Description**: 
- **Type**: selfType
- **Required**: Yes

#### `gameDef.playerProperties.[key].min`
- **Description**: 
- **Type**: selfType
- **Required**: No

#### `gameDef.playerProperties.[key].max`
- **Description**: 
- **Type**: selfType
- **Required**: No

#### `gameDef.playerProperties.[key].options`
- **Description**: 
- **Type**: array
- **Required**: No

#### `gameDef.playerProperties.[key].options.[arrayelement]`
- **Description**: An option to choose from
- **Type**: object
#### `gameDef.playerProperties.[key].options.[arrayelement]`
- **Description**: An option to choose from
- **Type**: object

#### `gameDef.playerProperties.[key].options.[arrayelement].label`
- **Description**: 
- **Type**: label
- **Required**: Yes

#### `gameDef.playerProperties.[key].options.[arrayelement].id`
- **Description**: 
- **Type**: string
- **Required**: Yes

## _gameDef.pluginMenu_
#### `gameDef.pluginMenu`
- **Description**: 
- **Type**: object
- **Required**: No

#### `gameDef.pluginMenu`
- **Description**: undefined
- **Type**: object

#### `gameDef.pluginMenu.options`
- **Description**: 
- **Type**: array
- **Required**: No

#### `gameDef.pluginMenu.options.[arrayelement]`
- **Description**: A plugin menu option
- **Type**: object
#### `gameDef.pluginMenu.options.[arrayelement]`
- **Description**: A plugin menu option
- **Type**: object

#### `gameDef.pluginMenu.options.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

#### `gameDef.pluginMenu.options.[arrayelement].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## _gameDef.preBuiltDecks_
#### `gameDef.preBuiltDecks`
- **Description**: Pre-built decks. The [key] is the deck ID.
- **Type**: object
- **Required**: No

#### `gameDef.preBuiltDecks`
- **Description**: Pre-built decks. The [key] is the deck ID.
- **Type**: object

#### `gameDef.preBuiltDecks.[key]`
- **Description**: A pre-built deck
- **Type**: object

#### `gameDef.preBuiltDecks.[key].label`
- **Description**: 
- **Type**: label
- **Required**: Yes

#### `gameDef.preBuiltDecks.[key].cards`
- **Description**: List of objects containing the card databaseIds to load, their quantity, and their loadGroupId
- **Type**: array
- **Required**: Yes

#### `gameDef.preBuiltDecks.[key].cards.[arrayelement]`
- **Description**: Load information for a card
- **Type**: object
#### `gameDef.preBuiltDecks.[key].cards.[arrayelement]`
- **Description**: Load information for a card
- **Type**: object

#### `gameDef.preBuiltDecks.[key].cards.[arrayelement].databaseId`
- **Description**: The databaseId of the card
- **Type**: string
- **Required**: Yes

#### `gameDef.preBuiltDecks.[key].cards.[arrayelement].quantity`
- **Description**: The quantity of the card to load
- **Type**: integer
- **Required**: Yes

#### `gameDef.preBuiltDecks.[key].cards.[arrayelement].loadGroupId`
- **Description**: The group ID to load the card into
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.groups"`

#### `gameDef.preBuiltDecks.[key].cards.[arrayelement].left`
- **Description**: Optional: If being loaded into a 'free' region type, the initial left position of the card
- **Type**: any
- **Required**: No

#### `gameDef.preBuiltDecks.[key].cards.[arrayelement].top`
- **Description**: Optional: If being loaded into a 'free' region type, the initial top position of the card
- **Type**: any
- **Required**: No

#### `gameDef.preBuiltDecks.[key].preLoadActionList`
- **Description**: The action list to call before the deck is loaded
- **Type**: actionList
- **Required**: No

#### `gameDef.preBuiltDecks.[key].postLoadActionList`
- **Description**: The action list to call after the deck is loaded
- **Type**: actionList
- **Required**: No

#### `gameDef.preBuiltDecks.[key].hideFromSearch`
- **Description**: Whether the deck should be hidden from the pre-built search menu
- **Type**: boolean
- **Required**: No

## _gameDef.preferences_
#### `gameDef.preferences`
- **Description**: User preferences.
- **Type**: object
- **Required**: No

#### `gameDef.preferences`
- **Description**: User preferences.
- **Type**: object

#### `gameDef.preferences.game`
- **Description**: List of game properties to display in the Preferences panel. Values a user sets in this way will be stored in their account and automatically applied when they create a game.
- **Type**: array
- **Required**: No

#### `gameDef.preferences.game.[arrayelement]`
- **Description**: A game property key
- **Type**: string
#### `gameDef.preferences.game.[arrayelement]`
- **Description**: A game property key
- **Type**: string

#### `gameDef.preferences.player`
- **Description**: List of player properties to display in the Preferences panel. Values a user sets in this way will be stored in their account and automatically applied when they sit in a seat.
- **Type**: array
- **Required**: No

#### `gameDef.preferences.player.[arrayelement]`
- **Description**: undefined
- **Type**: string
#### `gameDef.preferences.player.[arrayelement]`
- **Description**: undefined
- **Type**: string

## _gameDef.prompts_
#### `gameDef.prompts`
- **Description**: Plugin-defined prompts that can be called in any action list. The key is the prompt name, for example 'CHOOSE_PLAYER_I'.
- **Type**: object
- **Required**: No

#### `gameDef.prompts`
- **Description**: Plugin-defined prompts that can be called in any action list. The key is the prompt name, for example 'CHOOSE_PLAYER_I'.
- **Type**: object

#### `gameDef.prompts.[key]`
- **Description**: A plugin-defined prompt
- **Type**: object

#### `gameDef.prompts.[key].args`
- **Description**: The arguments of the prompt. Example: ['$PLAYER_I']
- **Type**: array
- **Required**: Yes

#### `gameDef.prompts.[key].args.[arrayelement]`
- **Description**: An argument of the prompt. Example: '$PLAYER_I'
- **Type**: string
#### `gameDef.prompts.[key].args.[arrayelement]`
- **Description**: An argument of the prompt. Example: '$PLAYER_I'
- **Type**: string

#### `gameDef.prompts.[key].message`
- **Description**: The message to display in the prompt
- **Type**: any
- **Required**: Yes

#### `gameDef.prompts.[key].options`
- **Description**: The options to choose from in the prompt
- **Type**: array
- **Required**: No

#### `gameDef.prompts.[key].options.[arrayelement]`
- **Description**: An option to choose from
- **Type**: object
#### `gameDef.prompts.[key].options.[arrayelement]`
- **Description**: An option to choose from
- **Type**: object

#### `gameDef.prompts.[key].options.[arrayelement].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

#### `gameDef.prompts.[key].options.[arrayelement].hotkey`
- **Description**: The hotkey to press to select the option. Example: '1'
- **Type**: string
- **Required**: No

#### `gameDef.prompts.[key].options.[arrayelement].code`
- **Description**: The DragnLang code to execute when the option is selected.
- **Type**: code
- **Required**: No

#### `gameDef.prompts.[key].optionsActionList`
- **Description**: 
- **Type**: actionList
- **Required**: No

## _gameDef.saveGame_
#### `gameDef.saveGame`
- **Description**: Settings for saving the game
- **Type**: object
- **Required**: No

#### `gameDef.saveGame`
- **Description**: Settings for saving the game
- **Type**: object

#### `gameDef.saveGame.metadata`
- **Description**: Metadata to save with the game, which will be displayed in the saved games section of the user profile.
- **Type**: object
- **Required**: No

#### `gameDef.saveGame.metadata`
- **Description**: Metadata to save with the game, which will be displayed in the saved games section of the user profile.
- **Type**: object

#### `gameDef.saveGame.metadata.[key]`
- **Description**: Either a value or an actionList that returns a value
- **Type**: any

## _gameDef.spawnExistingCardModal_
#### `gameDef.spawnExistingCardModal`
- **Description**: Settings for the 'Spawn Existing Card' modal
- **Type**: object
- **Required**: Yes

#### `gameDef.spawnExistingCardModal`
- **Description**: Settings for the 'Spawn Existing Card' modal
- **Type**: object

#### `gameDef.spawnExistingCardModal.columnProperties`
- **Description**: Face properties to display in the columns of the modal. Only the value for side A is displayed.
- **Type**: array
- **Required**: No

#### `gameDef.spawnExistingCardModal.columnProperties.[arrayelement]`
- **Description**: A face property
- **Type**: string
#### `gameDef.spawnExistingCardModal.columnProperties.[arrayelement]`
- **Description**: A face property
- **Type**: string

#### `gameDef.spawnExistingCardModal.loadGroupIds`
- **Description**: The group IDs to provide as options to load the card into
- **Type**: array
- **Required**: No

#### `gameDef.spawnExistingCardModal.loadGroupIds.[arrayelement]`
- **Description**: The group ID
- **Type**: string
#### `gameDef.spawnExistingCardModal.loadGroupIds.[arrayelement]`
- **Description**: The group ID
- **Type**: string

## _gameDef.stepReminderRegex_
#### `gameDef.stepReminderRegex`
- **Description**: List of step reminder regexes
- **Type**: array
- **Required**: No

#### `gameDef.stepReminderRegex.[arrayelement]`
- **Description**: A step reminder regex
- **Type**: object
#### `gameDef.stepReminderRegex.[arrayelement]`
- **Description**: A step reminder regex
- **Type**: object

#### `gameDef.stepReminderRegex.[arrayelement].faceProperty`
- **Description**: The face property to apply the regex to
- **Type**: string
- **Required**: Yes

#### `gameDef.stepReminderRegex.[arrayelement].regex`
- **Description**: The regex to match
- **Type**: string
- **Required**: Yes

#### `gameDef.stepReminderRegex.[arrayelement].stepId`
- **Description**: The stepId to place a reminder on
- **Type**: string
- **Required**: Yes

## _gameDef.steps_
#### `gameDef.steps`
- **Description**: Steps of the game. The [key] is the stepId.
- **Type**: object
- **Required**: No

#### `gameDef.steps`
- **Description**: Steps of the game. The [key] is the stepId.
- **Type**: object

#### `gameDef.steps.[key]`
- **Description**: A step of the game
- **Type**: object

#### `gameDef.steps.[key].phaseId`
- **Description**: The phaseId the step belongs to
- **Type**: string
- **Required**: Yes

#### `gameDef.steps.[key].label`
- **Description**: The label of the step
- **Type**: label
- **Required**: Yes

## _gameDef.stepOrder_
#### `gameDef.stepOrder`
- **Description**: List of stepIds in the order they should be displayed
- **Type**: array
- **Required**: No

#### `gameDef.stepOrder.[arrayelement]`
- **Description**: The stepId
- **Type**: string
#### `gameDef.stepOrder.[arrayelement]`
- **Description**: The stepId
- **Type**: string

## _gameDef.textBoxes_
#### `gameDef.textBoxes`
- **Description**: Definitions for text boxes that can be appliet to layouts. The [key] is the textBoxId.
- **Type**: object
- **Required**: No

#### `gameDef.textBoxes`
- **Description**: Definitions for text boxes that can be appliet to layouts. The [key] is the textBoxId.
- **Type**: object

#### `gameDef.textBoxes.[key]`
- **Description**: A text box definition
- **Type**: object

#### `gameDef.textBoxes.[key].content`
- **Description**: The content of the text box
- **Type**: any
- **Required**: Yes

## _gameDef.tokens_
#### `gameDef.tokens`
- **Description**: Token definitions. The [key] is the token type.
- **Type**: object
- **Required**: No

#### `gameDef.tokens`
- **Description**: Token definitions. The [key] is the token type.
- **Type**: object

#### `gameDef.tokens.[key]`
- **Description**: A token definition
- **Type**: object

#### `gameDef.tokens.[key].label`
- **Description**: The label of the token
- **Type**: label
- **Required**: Yes

#### `gameDef.tokens.[key].left`
- **Description**: The left position of the token
- **Type**: string
- **Required**: Yes

#### `gameDef.tokens.[key].top`
- **Description**: The top position of the token
- **Type**: string
- **Required**: Yes

#### `gameDef.tokens.[key].width`
- **Description**: The width of the token
- **Type**: string
- **Required**: Yes

#### `gameDef.tokens.[key].height`
- **Description**: The height of the token
- **Type**: string
- **Required**: Yes

#### `gameDef.tokens.[key].imageUrl`
- **Description**: The image URL of the token
- **Type**: string
- **Required**: Yes

#### `gameDef.tokens.[key].canBeNegative`
- **Description**: Whether the token can be negative
- **Type**: boolean
- **Required**: No

#### `gameDef.tokens.[key].hideLabel1`
- **Description**: Whether to hide label if the value is '1'
- **Type**: boolean
- **Required**: No

## _gameDef.topBarCounters_
#### `gameDef.topBarCounters`
- **Description**: Top bar counters
- **Type**: object
- **Required**: No

#### `gameDef.topBarCounters`
- **Description**: Top bar counters
- **Type**: object

#### `gameDef.topBarCounters.shared`
- **Description**: List of shared counters
- **Type**: array
- **Required**: No

#### `gameDef.topBarCounters.shared.[arrayelement]`
- **Description**: Details for a shared counter
- **Type**: object
#### `gameDef.topBarCounters.shared.[arrayelement]`
- **Description**: Details for a shared counter
- **Type**: object

#### `gameDef.topBarCounters.shared.[arrayelement].label`
- **Description**: The label of the counter
- **Type**: label
- **Required**: Yes

#### `gameDef.topBarCounters.shared.[arrayelement].imageUrl`
- **Description**: The image URL of the counter
- **Type**: string
- **Required**: Yes

#### `gameDef.topBarCounters.shared.[arrayelement].gameProperty`
- **Description**: The game property whose value is displayed
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.gameProperties"`

#### `gameDef.topBarCounters.player`
- **Description**: List of player counters
- **Type**: array
- **Required**: No

#### `gameDef.topBarCounters.player.[arrayelement]`
- **Description**: Details for a player counter
- **Type**: object
#### `gameDef.topBarCounters.player.[arrayelement]`
- **Description**: Details for a player counter
- **Type**: object

#### `gameDef.topBarCounters.player.[arrayelement].label`
- **Description**: The label of the counter
- **Type**: label
- **Required**: Yes

#### `gameDef.topBarCounters.player.[arrayelement].imageUrl`
- **Description**: The image URL of the counter
- **Type**: string
- **Required**: Yes

#### `gameDef.topBarCounters.player.[arrayelement].playerProperty`
- **Description**: The player property whose value is displayed
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.playerProperties"`

## _gameDef.touchBar_
#### `gameDef.touchBar`
- **Description**: List of touch bar rows
- **Type**: array
- **Required**: No

#### `gameDef.touchBar.[arrayelement]`
- **Description**: A touch bar row, which is a list of touch bar buttons
- **Type**: array
#### `gameDef.touchBar.[arrayelement]`
- **Description**: A touch bar row, which is a list of touch bar buttons
- **Type**: array

## _gameDef.imageUrlPrefix_
#### `gameDef.imageUrlPrefix`
- **Description**: Object describing the prefix to add to image URLs. The [key] is the language. This can be used to reduce character count in the TSV if many URLs contain a similar prefix. It can be used for localization if your images are hosted in such a way that the the URLs for the same card in different languages have the save suffix but different prefix. Example: {'Default': 'https://hostingsite.com/English/', 'English': 'https://hostingsite.com/English/', 'French': 'https://hostingsite.com/French/'}
- **Type**: object
- **Required**: No

#### `gameDef.imageUrlPrefix`
- **Description**: Object describing the prefix to add to image URLs. The [key] is the language. This can be used to reduce character count in the TSV if many URLs contain a similar prefix. It can be used for localization if your images are hosted in such a way that the the URLs for the same card in different languages have the save suffix but different prefix. Example: {'Default': 'https://hostingsite.com/English/', 'English': 'https://hostingsite.com/English/', 'French': 'https://hostingsite.com/French/'}
- **Type**: object

#### `gameDef.imageUrlPrefix.[key]`
- **Description**: The image URL prefix
- **Type**: string

