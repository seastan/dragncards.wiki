#### `gameDef`
- **Description**: The game definition schema
- **Type**: object
- **Required**: No

## `gameDef.pluginName`
- **Description**: The name of the plugin
- **Type**: string
- **Required**: Yes

## `gameDef.tutorialUrl`
- **Description**: The URL of the tutorial
- **Type**: string
- **Required**: No

## `gameDef.minPlayers`
- **Description**: The minimum number of players
- **Type**: integer
- **Required**: Yes

## `gameDef.maxPlayers`
- **Description**: The maximum number of players
- **Type**: integer
- **Required**: Yes

## `gameDef.backgroundUrl`
- **Description**: The URL of the background image
- **Type**: string
- **Required**: No

## `gameDef.loadPreBuiltOnNewGame`
- **Description**: If set to true, it will open the pre-built deck menu when the game starts
- **Type**: boolean
- **Required**: No

## `gameDef.vacantSeatOnNewGame`
- **Description**: If set to true, the user that created the room for the game will not be automatically seated in the player1 seat.
- **Type**: boolean
- **Required**: No

## `gameDef.actionLists`
- **Description**: Predefined action lists that care called using hotkeys or clicking on buttons. The key is the actionListId.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: An action list
- **Type**: actionList
- **Required**: No

## `gameDef.announcements`
- **Description**: List of announcements that are displayed to users in the 'Create Room' lobby
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A single announcement
- **Type**: string
- **Required**: No

## `gameDef.automation`
- **Description**: Automation settings
- **Type**: object
- **Required**: No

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

#### `[key]`
- **Description**: A rule that is triggered automatically by the game state
- **Type**: object
- **Required**: No

## `[key].type`
- **Description**: The type of rule
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"[\"trigger\", \"passive\"]"`

## `[key].listenTo`
- **Description**: The paths in the game state to listen to for changes
- **Type**: array
- **Required**: Yes

#### `[key]`
- **Description**: A path in the game state
- **Type**: any
- **Required**: No

## `[key].condition`
- **Description**: The condition that must be met for the rule to trigger
- **Type**: code
- **Required**: No

## `[key].then`
- **Description**: (`trigger` type only) The action list to call when the rule triggers
- **Type**: actionList
- **Required**: No

## `[key].onDo`
- **Description**: (`passive` type only) The action list to call when the condition is met
- **Type**: actionList
- **Required**: No

## `[key].offDo`
- **Description**: (`passive` type only) The action list to call when the condition is no longer met
- **Type**: actionList
- **Required**: No

#### `gameDef.automation.cards`
- **Description**: Card automation settings. Each key is a databaseId corresponding to a card.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: Rules for a specific card
- **Type**: object
- **Required**: No

## `[key].ability`
- **Description**: The abilities of the card, which can be triggered manually by the player. The key is the side of the card corresponding to the ability, such as 'A' or 'B'.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: An ability of the card's [key] side
- **Type**: actionList
- **Required**: No

## `[key].rules`
- **Description**: Rules that are triggered automatically by the card
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A rule that is triggered automatically by the card
- **Type**: object
- **Required**: No

## `[key].type`
- **Description**: The type of rule
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"[\"trigger\", \"passive\", \"entersPlay\", \"inPlay\"]"`

## `[key].listenTo`
- **Description**: The paths in the game state to listen to for changes
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A path in the game state
- **Type**: any
- **Required**: No

## `[key].condition`
- **Description**: The condition that must be met for the rule to trigger
- **Type**: code
- **Required**: No

## `[key].side`
- **Description**: The side of the card the rule belongs to
- **Type**: string
- **Required**: No

## `[key].then`
- **Description**: (`trigger` and `entersPlay` types only) The action list to call when the rule triggers
- **Type**: actionList
- **Required**: No

## `[key].onDo`
- **Description**: (`passive` and `whileInPlay` types only) The action list to call when the condition is met
- **Type**: actionList
- **Required**: No

## `[key].offDo`
- **Description**: (`passive` and `whileInPlay` types only) The action list to call when the condition is no longer met
- **Type**: actionList
- **Required**: No

## `gameDef.browse`
- **Description**: Settings for the browse group feature
- **Type**: object
- **Required**: Yes

#### `gameDef.browse.filterPropertySideA`
- **Description**: The property to filter on (only side A is supported). Example: 'type'
- **Type**: string
- **Required**: Yes

#### `gameDef.browse.filterValuesSideA`
- **Description**: The predefined options of filterPropertySideA to filter on (only side A is supported). Example: ['Ally', 'Attachment', 'Enemy']
- **Type**: array
- **Required**: Yes

#### `[key]`
- **Description**: A value of filterPropertySideA. Example: 'Ally'
- **Type**: string
- **Required**: No

#### `gameDef.browse.textPropertiesSideA`
- **Description**: The properties to search through when typing in the text box (only side A is supported). Example: ['name', 'text', 'traits']
- **Type**: array
- **Required**: Yes

#### `[key]`
- **Description**: A property to search through. Example: 'name'
- **Type**: any
- **Required**: No

## `gameDef.cardBacks`
- **Description**: Card back settings
- **Type**: object
- **Required**: Yes

#### `[key]`
- **Description**: A card back
- **Type**: object
- **Required**: No

## `[key].width`
- **Description**: The width of the card back
- **Type**: float
- **Required**: Yes

## `[key].height`
- **Description**: The height of the card back
- **Type**: float
- **Required**: Yes

## `[key].imageUrl`
- **Description**: The URL of the image to use as the card back
- **Type**: string
- **Required**: Yes

## `gameDef.cardMenu`
- **Description**: Settings for the card menu
- **Type**: object
- **Required**: No

#### `gameDef.cardMenu.moveToGroupIds`
- **Description**: The group IDs to provide as options to move the card to
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: The group ID
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.groups"`

#### `gameDef.cardMenu.suppress`
- **Description**: The options to suppress in the card menu
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: The option to suppress
- **Type**: string
- **Required**: No
- **Allowed values**: `"[\"Detach\", \"Attachment Direction\", \"Flip\", \"Delete\", \"Move To\", \"Show To\", \"Toggle Trigger\", \"Set Rotation\"]"`

#### `gameDef.cardMenu.options`
- **Description**: Custom options to display in the card menu
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A custom option to display in the card menu
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

## `[key].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## `[key].showIf`
- **Description**: The condition that must be met for the option to be displayed
- **Type**: code
- **Required**: No

## `gameDef.cardProperties`
- **Description**: Card properties
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A card property
- **Type**: object
- **Required**: No

## `[key].type`
- **Description**: The data type of the property
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"[\"boolean\", \"integer\", \"string\", \"float\"]"`

## `[key].default`
- **Description**: The default value of the property
- **Type**: any
- **Required**: Yes

## `gameDef.cardTypes`
- **Description**: Card types. The key is the name of the card type.
- **Type**: object
- **Required**: Yes

#### `[key]`
- **Description**: Details of the card type
- **Type**: object
- **Required**: No

## `[key].width`
- **Description**: The width of the card
- **Type**: float
- **Required**: Yes

## `[key].height`
- **Description**: The height of the card
- **Type**: float
- **Required**: Yes

## `[key].tokens`
- **Description**: The list of tokenIds that can be placed on the card
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A tokenId that can be placed on the card
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.tokens"`

## `[key].zoomFactor`
- **Description**: The scale factor of the card type
- **Type**: float
- **Required**: No

## `[key].canOnlyAttachToTypes`
- **Description**: List of card types that this card type can only attach to
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A card type that this card type can only attach to
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.cardTypes"`

## `[key].canOnlyHaveAttachmentsOfTypes`
- **Description**: List of card types that this card type can only have as attachments
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A card type that this card type can only have as attachments
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.cardTypes"`

## `gameDef.clearTableOptions`
- **Description**: Options for clearing the table
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A clear table option
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

## `[key].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## `gameDef.closeRoomOptions`
- **Description**: Options for closing the room
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: The label of the option
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

## `[key].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## `gameDef.deckbuilder`
- **Description**: Settings for the deckbuilder
- **Type**: object
- **Required**: No

#### `gameDef.deckbuilder.addButtons`
- **Description**: List of increment/decrement button values to add to the deckbuilder. Example: [1, 2, 3]
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: An increment/decrement button values to add to the deckbuilder
- **Type**: integer
- **Required**: No

#### `gameDef.deckbuilder.colorKey`
- **Description**: The face property to use set the text color in the builder
- **Type**: string
- **Required**: No

#### `gameDef.deckbuilder.colorValues`
- **Description**: List of hex color values to use to set the text color in the builder
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A hex color value to use to set the text color in the builder
- **Type**: string
- **Required**: No

#### `gameDef.deckbuilder.columns`
- **Description**: The columns to display in the deckbuilder
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A column to display in the deckbuilder
- **Type**: object
- **Required**: No

## `[key].propName`
- **Description**: The name of the face property to display
- **Type**: string
- **Required**: Yes

## `[key].label`
- **Description**: The label to display for the column
- **Type**: label
- **Required**: Yes

#### `gameDef.deckbuilder.spawnGroups`
- **Description**: List of groupIds to allow the user to load cards into.
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: groupId to allow the user to load cards into
- **Type**: object
- **Required**: No

## `[key].loadGroupId`
- **Description**: The group ID
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.groups"`

## `[key].label`
- **Description**: The label to display for the group
- **Type**: label
- **Required**: Yes

## `gameDef.deckMenu`
- **Description**: Settings for the pre-built deck menu
- **Type**: object
- **Required**: No

#### `gameDef.deckMenu.subMenus`
- **Description**: Second-level menus to display in the deck menu
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: Second-level menu option
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the second-level menu
- **Type**: label
- **Required**: Yes

## `[key].subMenus`
- **Description**: Third-level menus to display in the second-level menu
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: Third-level menu option
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the third-level menu
- **Type**: label
- **Required**: Yes

## `[key].deckLists`
- **Description**: The deck lists to display in the third-level menu
- **Type**: array
- **Required**: Yes

#### `[key]`
- **Description**: A deck list to display in the third-level menu
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the deck list
- **Type**: label
- **Required**: Yes

## `[key].deckListId`
- **Description**: The ID of the deck list
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.preBuiltDecks"`

## `[key].deckLists`
- **Description**: The deck lists to display in the second-level menu
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A deck list to display in the second-level menu
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the deck list
- **Type**: label
- **Required**: Yes

## `[key].deckListId`
- **Description**: The ID of the deck list
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.preBuiltDecks"`

#### `gameDef.deckMenu.deckLists`
- **Description**: The deck lists to display in the first-level deck menu
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A deck list to display in the first-level deck menu
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the deck list
- **Type**: label
- **Required**: Yes

## `[key].deckListId`
- **Description**: The ID of the deck list
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.preBuiltDecks"`

## `gameDef.defaultActions`
- **Description**: Default actions to perform when a card is tapped in touch mode. The conditions are checked in order, and the first one that is met is displayed.
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A default action
- **Type**: object
- **Required**: No

## `[key].actionList`
- **Description**: The action list to call when the card is tapped
- **Type**: actionList
- **Required**: Yes

## `[key].label`
- **Description**: The label of the action
- **Type**: label
- **Required**: Yes

## `[key].condition`
- **Description**: The condition that must be met for the action to be displayed
- **Type**: actionList
- **Required**: Yes

## `[key].position`
- **Description**: The position of the action in the menu bar
- **Type**: string
- **Required**: No
- **Allowed values**: `"[\"top\", \"bottom\"]"`

## `gameDef.faceProperties`
- **Description**: Card face properties
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A card face property. The key is the face property name.
- **Type**: object
- **Required**: No

## `[key].type`
- **Description**: The data type of the property
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"[\"boolean\", \"integer\", \"string\", \"float\"]"`

## `[key].default`
- **Description**: The default value of the property
- **Type**: selfType
- **Required**: Yes

## `gameDef.functions`
- **Description**: Plugin-defined functions that can be called in any action list. The key is the function name, for example 'SHUFFLE_PLAYER_I_DECK'.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A plugin-defined function
- **Type**: object
- **Required**: No

## `[key].args`
- **Description**: The arguments of the function. Example: ['$PLAYER_I']
- **Type**: any
- **Required**: No

#### `[key]`
- **Description**: An argument of the function. Example: '$PLAYER_I'
- **Type**: string
- **Required**: No

## `[key].code`
- **Description**: The DragnLang code to execute. Example: ['SHUFFLE_GROUP', '{{$PLAYER_I}}Deck']
- **Type**: code
- **Required**: Yes

## `gameDef.gameProperties`
- **Description**: Game properties
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A game property
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the property
- **Type**: label
- **Required**: No

## `[key].type`
- **Description**: The data type of the property
- **Type**: string
- **Required**: Yes

## `[key].default`
- **Description**: The default value of the property
- **Type**: selfType
- **Required**: Yes

## `[key].min`
- **Description**: The minimum value of the property
- **Type**: selfType
- **Required**: No

## `[key].max`
- **Description**: The maximum value of the property
- **Type**: selfType
- **Required**: No

## `[key].options`
- **Description**: If the type is 'option', these are the options to choose from
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: An option to choose from
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

## `[key].id`
- **Description**: The ID of the option, which the game property will be set to when selected
- **Type**: string
- **Required**: Yes

## `gameDef.groupMenu`
- **Description**: Settings for the group hamburger menu
- **Type**: object
- **Required**: No

#### `gameDef.groupMenu.peekAtTopN`
- **Description**: List of options for the number of cards to peek at the top of the group. Example: [5, 10]
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: The number of cards to peek at the top of the group
- **Type**: integer
- **Required**: No

#### `gameDef.groupMenu.moveToGroupIds`
- **Description**: The group IDs to provide as options to move the cards in the group to
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: The group ID
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.groups"`

#### `gameDef.groupMenu.suppress`
- **Description**: List of options to suppress in the group menu
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: The option to suppress
- **Type**: string
- **Required**: No
- **Allowed values**: `"[\"Browse\", \"Look at top\", \"Look at top X\", \"Choose Random\", \"Set Visibility\", \"Move To\"]"`

#### `gameDef.groupMenu.options`
- **Description**: Custom options to display in the group menu
- **Type**: array
- **Required**: Yes

#### `[key]`
- **Description**: A custom option to display in the group menu
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

## `[key].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## `gameDef.groupTypes`
- **Description**: Group type definitions. Any properties of a group type that are defined will be passed onto any groups that are given that type.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A group type
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the group type
- **Type**: label
- **Required**: No

## `[key].tableLabel`
- **Description**: The label of the group type in the table
- **Type**: label
- **Required**: No

## `[key].canHaveAttachments`
- **Description**: Whether the group can have attachments
- **Type**: boolean
- **Required**: No

## `[key].shuffleOnLoad`
- **Description**: Whether the group should be shuffled when loaded
- **Type**: boolean
- **Required**: No

## `[key].onCardEnter`
- **Description**: Properties to apply to a card when it enters the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: The value to apply to the card's [key] property
- **Type**: any
- **Required**: No

## `[key].onCardLeave`
- **Description**: Properties to apply to a card when it leaves the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: The value to apply to the card's [key] property
- **Type**: any
- **Required**: No

## `[key].menuOptions`
- **Description**: Options to display in the group hamburger menu
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A menu option to display in the group hamburger menu
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

## `[key].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

#### `[key]`
- **Description**: 
- **Type**: any
- **Required**: No

## `gameDef.groups`
- **Description**: Group definitions
- **Type**: object
- **Required**: Yes

#### `[key]`
- **Description**: Definition of a group
- **Type**: object
- **Required**: No

## `[key].groupType`
- **Description**: The type of the group
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.groupTypes"`

## `[key].label`
- **Description**: The label of the group
- **Type**: label
- **Required**: Yes

## `[key].tableLabel`
- **Description**: The label of the group in the table
- **Type**: label
- **Required**: No

## `[key].canHaveAttachments`
- **Description**: Whether the group can have attachments
- **Type**: boolean
- **Required**: No

## `[key].shuffleOnLoad`
- **Description**: Whether the group should be shuffled when loaded
- **Type**: boolean
- **Required**: No

## `[key].onCardEnter`
- **Description**: Properties to apply to a card when it enters the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: The value to apply to the card's [key] property
- **Type**: any
- **Required**: No

## `[key].onCardLeave`
- **Description**: Properties to apply to a card when it leaves the group. The key is the cardProperty to set, and the value is the value to set it to.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: The value to apply to the card's [key] property
- **Type**: any
- **Required**: No

## `[key].menuOptions`
- **Description**: Options to display in the group hamburger menu
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A menu option to display in the group hamburger menu
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

## `[key].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

#### `[key]`
- **Description**: Value of some arbitrary [key] you can define, which the group will have when the game starts
- **Type**: any
- **Required**: No

## `gameDef.hotkeys`
- **Description**: 
- **Type**: object
- **Required**: No

#### `gameDef.hotkeys.token`
- **Description**: List of hotkeys for tokens
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A hotkey for a token
- **Type**: object
- **Required**: No

## `[key].key`
- **Description**: The key to press
- **Type**: string
- **Required**: Yes

## `[key].tokenType`
- **Description**: The token type to spawn
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.tokens"`

## `[key].label`
- **Description**: The label of the hotkey
- **Type**: label
- **Required**: Yes

#### `gameDef.hotkeys.game`
- **Description**: List of hotkeys for game actions
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A hotkey for a game action
- **Type**: object
- **Required**: No

## `[key].key`
- **Description**: The key to press
- **Type**: string
- **Required**: Yes

## `[key].actionList`
- **Description**: The action list to call when the key is pressed
- **Type**: actionList
- **Required**: Yes

## `[key].label`
- **Description**: The label of the hotkey
- **Type**: label
- **Required**: Yes

#### `gameDef.hotkeys.card`
- **Description**: Hotkeys for cards
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A hotkey for a card
- **Type**: object
- **Required**: No

## `[key].key`
- **Description**: The key to press
- **Type**: string
- **Required**: Yes

## `[key].actionList`
- **Description**: The action list to call when the key is pressed
- **Type**: actionList
- **Required**: Yes

## `[key].label`
- **Description**: The label of the hotkey
- **Type**: label
- **Required**: Yes

## `gameDef.labels`
- **Description**: Labels used in the game. The [key] is the labelId, and it can be used for any label in the gameDef by referencing it via `id:labelId`. This is optional, and mainly used for localization. For example, if you have some button with the label 'Draw Card', you can instead define a label `drawCard: {'English': 'Draw Card', 'Spanish': 'Robar Carta'}` and then use `id:drawCard` as the label for the button.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: 
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: The label text
- **Type**: string
- **Required**: No

## `gameDef.layoutMenu`
- **Description**: Layout menu options
- **Type**: array
- **Required**: Yes

#### `[key]`
- **Description**: A layout menu option
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label to display in the layout menu
- **Type**: label
- **Required**: Yes

## `[key].layoutId`
- **Description**: The ID of the layout
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.layouts"`

## `[key].numPlayers`
- **Description**: The number of players the layout supports
- **Type**: any
- **Required**: Yes

## `gameDef.layouts`
- **Description**: Layout definitions
- **Type**: object
- **Required**: Yes

#### `[key]`
- **Description**: Definition of a layout
- **Type**: object
- **Required**: No

## `[key].postSetActionList`
- **Description**: The action list to call after the layout is set
- **Type**: actionList
- **Required**: No

## `[key].cardSize`
- **Description**: The size of the cards in the layout
- **Type**: float
- **Required**: Yes

## `[key].rowSpacing`
- **Description**: The spacing between rows in the layout
- **Type**: float
- **Required**: Yes

## `[key].chat`
- **Description**: Chat settings
- **Type**: object
- **Required**: Yes

#### `[key].chat.left`
- **Description**: The left position of the chat
- **Type**: any
- **Required**: Yes

#### `[key].chat.top`
- **Description**: The top position of the chat
- **Type**: any
- **Required**: Yes

#### `[key].chat.width`
- **Description**: The width of the chat
- **Type**: any
- **Required**: Yes

#### `[key].chat.height`
- **Description**: The height of the chat
- **Type**: any
- **Required**: Yes

## `[key].regions`
- **Description**: Regions in the layout
- **Type**: object
- **Required**: Yes

#### `[key]`
- **Description**: A region in the layout
- **Type**: object
- **Required**: No

## `[key].groupId`
- **Description**: The group ID
- **Type**: groupId
- **Required**: Yes

## `[key].type`
- **Description**: The type of the region
- **Type**: string
- **Required**: Yes

## `[key].direction`
- **Description**: The direction of the region
- **Type**: string
- **Required**: No

## `[key].left`
- **Description**: The left position of the region
- **Type**: any
- **Required**: Yes

## `[key].top`
- **Description**: The top position of the region
- **Type**: any
- **Required**: Yes

## `[key].width`
- **Description**: The width of the region
- **Type**: any
- **Required**: Yes

## `[key].height`
- **Description**: The height of the region
- **Type**: any
- **Required**: Yes

## `[key].style`
- **Description**: The style of the region, in the form of a CSS object. Example: {'background-color': 'red'}
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A CSS style property
- **Type**: string
- **Required**: No

## `[key].layerIndex`
- **Description**: The layer index of the region. Higher index regions are drawn on top of lower index regions.
- **Type**: integer
- **Required**: No

## `[key].hideTitle`
- **Description**: Whether to hide the title of the region
- **Type**: boolean
- **Required**: No

## `[key].showMenu`
- **Description**: Whether to show the hamburger menu for the region
- **Type**: boolean
- **Required**: No

## `[key].visible`
- **Description**: Whether the region is visible
- **Type**: boolean
- **Required**: No

## `[key].cardSizeFactor`
- **Description**: The scale factor of the card size in the region
- **Type**: float
- **Required**: No

## `[key].disableDroppableAttachments`
- **Description**: Whether to disable dropping attachments on cards in the region
- **Type**: boolean
- **Required**: No

## `[key].tableButtons`
- **Description**: Buttons to display on the table. The [key] is the buttonId.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A button to display on the table
- **Type**: object
- **Required**: No

## `[key].actionList`
- **Description**: The action list to call when the button is clicked
- **Type**: actionList
- **Required**: Yes

## `[key].label`
- **Description**: The label of the button
- **Type**: label
- **Required**: Yes

## `[key].left`
- **Description**: The left position of the button
- **Type**: any
- **Required**: Yes

## `[key].top`
- **Description**: The top position of the button
- **Type**: any
- **Required**: Yes

## `[key].width`
- **Description**: The width of the button
- **Type**: any
- **Required**: Yes

## `[key].height`
- **Description**: The height of the button
- **Type**: any
- **Required**: Yes

## `[key].textBoxes`
- **Description**: Text boxes to display on the table. The [key] is the textBoxId.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A text box to display on the table
- **Type**: object
- **Required**: No

## `[key].left`
- **Description**: The left position of the text box
- **Type**: any
- **Required**: Yes

## `[key].top`
- **Description**: The top position of the text box
- **Type**: any
- **Required**: Yes

## `[key].width`
- **Description**: The width of the text box
- **Type**: any
- **Required**: Yes

## `[key].height`
- **Description**: The height of the text box
- **Type**: any
- **Required**: Yes

## `[key].visible`
- **Description**: Whether the text box is visible
- **Type**: boolean
- **Required**: No

## `gameDef.phases`
- **Description**: Phases of the game. The [key] is the phaseId.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A phase of the game
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the phase
- **Type**: label
- **Required**: Yes

## `[key].height`
- **Description**: The screen height of the phase label
- **Type**: string
- **Required**: Yes

## `gameDef.phaseOrder`
- **Description**: List of phaseIds in the order they should be displayed
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: The phaseId
- **Type**: string
- **Required**: No

## `gameDef.playerProperties`
- **Description**: Player properties. The [key] is the player property name.
- **Type**: object
- **Required**: Yes

#### `[key]`
- **Description**: A player property
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the property
- **Type**: label
- **Required**: No

## `[key].type`
- **Description**: The data type of the property
- **Type**: string
- **Required**: Yes

## `[key].default`
- **Description**: 
- **Type**: selfType
- **Required**: Yes

## `[key].min`
- **Description**: 
- **Type**: selfType
- **Required**: No

## `[key].max`
- **Description**: 
- **Type**: selfType
- **Required**: No

## `[key].options`
- **Description**: 
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: An option to choose from
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: 
- **Type**: label
- **Required**: Yes

## `[key].id`
- **Description**: 
- **Type**: string
- **Required**: Yes

## `gameDef.pluginMenu`
- **Description**: 
- **Type**: object
- **Required**: No

#### `gameDef.pluginMenu.options`
- **Description**: 
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A plugin menu option
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

## `[key].actionList`
- **Description**: The action list to call when the option is selected
- **Type**: actionList
- **Required**: Yes

## `gameDef.preBuiltDecks`
- **Description**: Pre-built decks. The [key] is the deck ID.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A pre-built deck
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: 
- **Type**: label
- **Required**: Yes

## `[key].cards`
- **Description**: List of objects containing the card databaseIds to load, their quantity, and their loadGroupId
- **Type**: array
- **Required**: Yes

#### `[key]`
- **Description**: Load information for a card
- **Type**: object
- **Required**: No

## `[key].databaseId`
- **Description**: The databaseId of the card
- **Type**: string
- **Required**: Yes

## `[key].quantity`
- **Description**: The quantity of the card to load
- **Type**: integer
- **Required**: Yes

## `[key].loadGroupId`
- **Description**: The group ID to load the card into
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.groups"`

## `[key].left`
- **Description**: Optional: If being loaded into a 'free' region type, the initial left position of the card
- **Type**: any
- **Required**: No

## `[key].top`
- **Description**: Optional: If being loaded into a 'free' region type, the initial top position of the card
- **Type**: any
- **Required**: No

## `[key].preLoadActionList`
- **Description**: The action list to call before the deck is loaded
- **Type**: actionList
- **Required**: No

## `[key].postLoadActionList`
- **Description**: The action list to call after the deck is loaded
- **Type**: actionList
- **Required**: No

## `[key].hideFromSearch`
- **Description**: Whether the deck should be hidden from the pre-built search menu
- **Type**: boolean
- **Required**: No

## `gameDef.preferences`
- **Description**: User preferences.
- **Type**: object
- **Required**: No

#### `gameDef.preferences.game`
- **Description**: List of game properties to display in the Preferences panel. Values a user sets in this way will be stored in their account and automatically applied when they create a game.
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A game property key
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.gameProperties"`

#### `gameDef.preferences.player`
- **Description**: List of player properties to display in the Preferences panel. Values a user sets in this way will be stored in their account and automatically applied when they sit in a seat.
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: 
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.playerProperties"`

## `gameDef.prompts`
- **Description**: Plugin-defined prompts that can be called in any action list. The key is the prompt name, for example 'CHOOSE_PLAYER_I'.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A plugin-defined prompt
- **Type**: object
- **Required**: No

## `[key].args`
- **Description**: The arguments of the prompt. Example: ['$PLAYER_I']
- **Type**: array
- **Required**: Yes

#### `[key]`
- **Description**: An argument of the prompt. Example: '$PLAYER_I'
- **Type**: string
- **Required**: No

## `[key].message`
- **Description**: The message to display in the prompt
- **Type**: any
- **Required**: Yes

## `[key].options`
- **Description**: The options to choose from in the prompt
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: An option to choose from
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the option
- **Type**: label
- **Required**: Yes

## `[key].hotkey`
- **Description**: The hotkey to press to select the option. Example: '1'
- **Type**: string
- **Required**: No

## `[key].code`
- **Description**: The DragnLang code to execute when the option is selected.
- **Type**: code
- **Required**: No

## `[key].optionsActionList`
- **Description**: 
- **Type**: actionList
- **Required**: No

## `gameDef.saveGame`
- **Description**: Settings for saving the game
- **Type**: object
- **Required**: No

#### `gameDef.saveGame.metadata`
- **Description**: Metadata to save with the game, which will be displayed in the saved games section of the user profile.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: Either a value or an actionList that returns a value
- **Type**: any
- **Required**: No

## `gameDef.spawnExistingCardModal`
- **Description**: Settings for the 'Spawn Existing Card' modal
- **Type**: object
- **Required**: Yes

#### `gameDef.spawnExistingCardModal.columnProperties`
- **Description**: Face properties to display in the columns of the modal. Only the value for side A is displayed.
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A face property
- **Type**: string
- **Required**: No

#### `gameDef.spawnExistingCardModal.loadGroupIds`
- **Description**: The group IDs to provide as options to load the card into
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: The group ID
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.groups"`

## `gameDef.stepReminderRegex`
- **Description**: List of step reminder regexes
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A step reminder regex
- **Type**: object
- **Required**: No

## `[key].faceProperty`
- **Description**: The face property to apply the regex to
- **Type**: string
- **Required**: Yes

## `[key].regex`
- **Description**: The regex to match
- **Type**: string
- **Required**: Yes

## `[key].stepId`
- **Description**: The stepId to place a reminder on
- **Type**: string
- **Required**: Yes

## `gameDef.steps`
- **Description**: Steps of the game. The [key] is the stepId.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A step of the game
- **Type**: object
- **Required**: No

## `[key].phaseId`
- **Description**: The phaseId the step belongs to
- **Type**: string
- **Required**: Yes

## `[key].label`
- **Description**: The label of the step
- **Type**: label
- **Required**: Yes

## `gameDef.stepOrder`
- **Description**: List of stepIds in the order they should be displayed
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: The stepId
- **Type**: string
- **Required**: No

## `gameDef.textBoxes`
- **Description**: Definitions for text boxes that can be appliet to layouts. The [key] is the textBoxId.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A text box definition
- **Type**: object
- **Required**: No

## `[key].content`
- **Description**: The content of the text box
- **Type**: any
- **Required**: Yes

## `gameDef.tokens`
- **Description**: Token definitions. The [key] is the token type.
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: A token definition
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the token
- **Type**: label
- **Required**: Yes

## `[key].left`
- **Description**: The left position of the token
- **Type**: string
- **Required**: Yes

## `[key].top`
- **Description**: The top position of the token
- **Type**: string
- **Required**: Yes

## `[key].width`
- **Description**: The width of the token
- **Type**: string
- **Required**: Yes

## `[key].height`
- **Description**: The height of the token
- **Type**: string
- **Required**: Yes

## `[key].imageUrl`
- **Description**: The image URL of the token
- **Type**: string
- **Required**: Yes

## `[key].canBeNegative`
- **Description**: Whether the token can be negative
- **Type**: boolean
- **Required**: No

## `[key].hideLabel1`
- **Description**: Whether to hide label if the value is '1'
- **Type**: boolean
- **Required**: No

## `gameDef.topBarCounters`
- **Description**: Top bar counters
- **Type**: object
- **Required**: No

#### `gameDef.topBarCounters.shared`
- **Description**: List of shared counters
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: Details for a shared counter
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the counter
- **Type**: label
- **Required**: Yes

## `[key].imageUrl`
- **Description**: The image URL of the counter
- **Type**: string
- **Required**: Yes

## `[key].gameProperty`
- **Description**: The game property whose value is displayed
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.gameProperties"`

#### `gameDef.topBarCounters.player`
- **Description**: List of player counters
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: Details for a player counter
- **Type**: object
- **Required**: No

## `[key].label`
- **Description**: The label of the counter
- **Type**: label
- **Required**: Yes

## `[key].imageUrl`
- **Description**: The image URL of the counter
- **Type**: string
- **Required**: Yes

## `[key].playerProperty`
- **Description**: The player property whose value is displayed
- **Type**: string
- **Required**: Yes
- **Allowed values**: `"gameDef.playerProperties"`

## `gameDef.touchBar`
- **Description**: List of touch bar rows
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A touch bar row, which is a list of touch bar buttons
- **Type**: array
- **Required**: No

#### `[key]`
- **Description**: A touch bar button
- **Type**: object
- **Required**: No

## `[key].id`
- **Description**: The button ID
- **Type**: string
- **Required**: No

## `[key].label`
- **Description**: The label of the button
- **Type**: label
- **Required**: No

## `[key].imageUrl`
- **Description**: The image URL of the button
- **Type**: string
- **Required**: No

## `[key].actionType`
- **Description**: The type of action to perform when the button is clicked
- **Type**: string
- **Required**: No
- **Allowed values**: `"[\"token\", \"card\", \"game\", \"engine\"]"`

## `[key].tokenType`
- **Description**: The token type to spawn when the button is clicked
- **Type**: string
- **Required**: No
- **Allowed values**: `"gameDef.tokens"`

## `[key].actionList`
- **Description**: The action list to call when the button is clicked
- **Type**: actionList
- **Required**: No

## `gameDef.imageUrlPrefix`
- **Description**: Object describing the prefix to add to image URLs. The [key] is the language. This can be used to reduce character count in the TSV if many URLs contain a similar prefix. It can be used for localization if your images are hosted in such a way that the the URLs for the same card in different languages have the save suffix but different prefix. Example: {'Default': 'https://hostingsite.com/English/', 'English': 'https://hostingsite.com/English/', 'French': 'https://hostingsite.com/French/'}
- **Type**: object
- **Required**: No

#### `[key]`
- **Description**: The image URL prefix
- **Type**: string
- **Required**: No

