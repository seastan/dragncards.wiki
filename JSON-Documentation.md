JSON documentation

The JSON files contain all the information about the game, apart from the cards themselves. It is also called the "Game Definition". I have chosen the JSON format because it is easy for humans to read and edit by hand.

Your plugin may consist of one large JSON file containing all the game settings, but I recommend splitting it into multiple files defining different aspects of the game in order to make maintenance easier.

To start, I recommend cloning an existing game definition and modifying it, rather than building once from scratch. An example can be found here: https://github.com/seastan/dragncards-lotrlcg-plugin

### Automation

To add custom automation to your plugin you will need to use DragnLang. Documentation for that can be found in the sidebar.

# JSON Schema

# Plugin Name

The name of the plugin

- **Type**: string
- **Required**: Yes

# tutorialUrl

The URL of the tutorial

- **Type**: string
- **Required**: No

# minPlayers

The minimum number of players

- **Type**: integer
- **Required**: Yes

# maxPlayers

The maximum number of players

- **Type**: integer
- **Required**: Yes

# backgroundUrl

The URL of the background image

- **Type**: string
- **Required**: No

# loadPreBuiltOnNewGame

If set to true, it will open the pre-built deck menu when the game starts

- **Type**: boolean
- **Required**: No

# vacantSeatOnNewGame

If set to true, the user that created the room for the game will not be automatically seated in the player1 seat.

- **Type**: boolean
- **Required**: No

# actionLists

Predefined action lists that care called using hotkeys, clicking on buttons, etc.

- **Type**: object
- **Required**: No

# announcements

Announcements that are displayed to users in the 'Create Room' lobby

- **Type**: array
- **Required**: No

  - **Items**:
# automation

Automation settings

- **Type**: object
- **Required**: No

## postNewGameActionList

Action list that is called right after a new game is created

- **Type**: actionList
- **Required**: No

## postSitDownActionList

Action list that is called right after a player sits down

- **Type**: actionList
- **Required**: No

## postLoadActionList

Action list that is called right after a deck is loaded

- **Type**: actionList
- **Required**: No

## preLoadActionList

Action list that is called right before a deck is loaded

- **Type**: actionList
- **Required**: No

## gameRules

Game rules

- **Type**: array
- **Required**: No

    - **Items**:
### type

The type of rule

- **Type**: string
- **Required**: Yes

### listenTo

The path in the game state to listen to for changes

- **Type**: array
- **Required**: Yes

      - **Items**:
### condition

The condition that must be met for the rule to trigger

- **Type**: array
- **Required**: Yes

      - **Items**:
### then

(`trigger` type only) The action list to call when the rule triggers

- **Type**: actionList
- **Required**: No

### onDo

(`passive` type only) The action list to call when the condition is met

- **Type**: actionList
- **Required**: No

### offDo

(`passive` type only) The action list to call when the condition is no longer met

- **Type**: actionList
- **Required**: No

## cards

Card automation settings

- **Type**: object
- **Required**: No

### ability

The ability of the card, which can be triggered manually by the player

- **Type**: object
- **Required**: No

### rules

Rules that are triggered automatically by the card

- **Type**: array
- **Required**: No

      - **Items**:
#### type

The type of rule

- **Type**: string
- **Required**: Yes

#### listenTo

The path in the game state to listen to for changes

- **Type**: array
- **Required**: No

        - **Items**:
#### condition

The condition that must be met for the rule to trigger

- **Type**: array
- **Required**: No

        - **Items**:
#### side

The side of the card the rule belongs to

- **Type**: string
- **Required**: No

#### then

(`trigger` and `entersPlay` types only) The action list to call when the rule triggers

- **Type**: actionList
- **Required**: No

#### onDo

(`passive` and `whileInPlay` types only) The action list to call when the condition is met

- **Type**: actionList
- **Required**: No

#### offDo

(`passive` and `whileInPlay` types only) The action list to call when the condition is no longer met

- **Type**: actionList
- **Required**: No

# browse

Settings for the browse group feature

- **Type**: object
- **Required**: Yes

## filterPropertySideA

The property to filter on (only side A is supported)

- **Type**: string
- **Required**: Yes

## filterValuesSideA

The values to filter on (only side A is supported)

- **Type**: array
- **Required**: Yes

    - **Items**:
## textPropertiesSideA

The properties to search through when typing in the text box (only side A is supported)

- **Type**: array
- **Required**: Yes

    - **Items**:
# cardBacks

Card back settings

- **Type**: object
- **Required**: Yes

## width

The width of the card back

- **Type**: float
- **Required**: Yes

## height

The height of the card back

- **Type**: float
- **Required**: Yes

## imageUrl

The URL of the image to use as the card back

- **Type**: string
- **Required**: Yes

# cardMenu

Settings for the card menu

- **Type**: object
- **Required**: No

## moveToGroupIds

The group IDs to provide as options to move the card to

- **Type**: array
- **Required**: No

    - **Items**:
## suppress

The options to suppress in the card menu

- **Type**: array
- **Required**: No

    - **Items**:
## options

Custom options to display in the card menu

- **Type**: array
- **Required**: No

    - **Items**:
### label

The label of the option

- **Type**: label
- **Required**: Yes

### actionList

The action list to call when the option is selected

- **Type**: actionList
- **Required**: Yes

### showIf

The condition that must be met for the option to be displayed

- **Type**: code
- **Required**: No

# cardProperties

Card properties

- **Type**: object
- **Required**: No

## type

The data type of the property

- **Type**: string
- **Required**: Yes

## default

The default value of the property

- **Type**: any
- **Required**: Yes

# cardTypes

Card types

- **Type**: object
- **Required**: Yes

## width

The width of the card

- **Type**: float
- **Required**: Yes

## height

The height of the card

- **Type**: float
- **Required**: Yes

## tokens

The tokens that can be placed on the card

- **Type**: array
- **Required**: No

    - **Items**:
## zoomFactor

The scale factor of the card type

- **Type**: float
- **Required**: No

## canOnlyAttachToTypes

The card types that this card type can only attach to

- **Type**: array
- **Required**: No

    - **Items**:
## canOnlyHaveAttachmentsOfTypes

The card types that this card type can only have as attachments

- **Type**: array
- **Required**: No

    - **Items**:
# clearTableOptions

Options for clearing the table

- **Type**: array
- **Required**: No

  - **Items**:
## label

The label of the option

- **Type**: label
- **Required**: Yes

## actionList

The action list to call when the option is selected

- **Type**: actionList
- **Required**: Yes

# closeRoomOptions

Options for closing the room

- **Type**: array
- **Required**: No

  - **Items**:
## label

The label of the option

- **Type**: label
- **Required**: Yes

## actionList

The action list to call when the option is selected

- **Type**: actionList
- **Required**: Yes

# deckbuilder

Settings for the deckbuilder

- **Type**: object
- **Required**: No

## addButtons

Buttons to add to the deckbuilder

- **Type**: array
- **Required**: No

    - **Items**:
## colorKey

The face property to use set the text color in the builder

- **Type**: string
- **Required**: No

## colorValues

List of hex color values to use to set the text color in the builder

- **Type**: object
- **Required**: No

## columns

The columns to display in the deckbuilder

- **Type**: array
- **Required**: No

    - **Items**:
### propName

The name of the face property to display

- **Type**: string
- **Required**: Yes

### label

The label to display for the column

- **Type**: label
- **Required**: Yes

## spawnGroups

The groups to allow the user to load cards into.

- **Type**: array
- **Required**: No

    - **Items**:
### loadGroupId

The group ID

- **Type**: string
- **Required**: Yes

### label

The label to display for the group

- **Type**: label
- **Required**: Yes

# deckMenu

Settings for the pre-built deck menu

- **Type**: object
- **Required**: No

## subMenus

Second-level menus to display in the deck menu

- **Type**: array
- **Required**: No

    - **Items**:
### label

The label of the second-level menu

- **Type**: label
- **Required**: Yes

### subMenus

Third-level menus to display in the second-level menu

- **Type**: array
- **Required**: No

      - **Items**:
#### label

The label of the third-level menu

- **Type**: label
- **Required**: Yes

#### deckLists

The deck lists to display in the third-level menu

- **Type**: array
- **Required**: Yes

        - **Items**:
##### label

The label of the deck list

- **Type**: label
- **Required**: Yes

##### deckListId

The ID of the deck list

- **Type**: string
- **Required**: Yes

### deckLists

The deck lists to display in the second-level menu

- **Type**: array
- **Required**: No

      - **Items**:
#### label

The label of the deck list

- **Type**: label
- **Required**: Yes

#### deckListId

The ID of the deck list

- **Type**: string
- **Required**: Yes

## deckLists

The deck lists to display in the first-level deck menu

- **Type**: array
- **Required**: No

    - **Items**:
### label

The label of the deck list

- **Type**: label
- **Required**: Yes

### deckListId

The ID of the deck list

- **Type**: string
- **Required**: Yes

# defaultActions

Default actions to perform when a card is tapped in touch mode. The conditions are checked in order, and the first one that is met is displayed.

- **Type**: array
- **Required**: No

  - **Items**:
## actionList

The action list to call when the card is tapped

- **Type**: actionList
- **Required**: Yes

## label

The label of the action

- **Type**: label
- **Required**: Yes

## condition

The condition that must be met for the action to be displayed

- **Type**: actionList
- **Required**: Yes

## position

The position of the action in the menu bar

- **Type**: string
- **Required**: No

# faceProperties

Card face properties

- **Type**: object
- **Required**: No

## type

The data type of the property

- **Type**: string
- **Required**: Yes

## default

The default value of the property

- **Type**: selfType
- **Required**: Yes

# functions

Plugin-defined functions that can be called in any action list

- **Type**: object
- **Required**: No

## args

The arguments of the function

- **Type**: any
- **Required**: No

## code

The DragnLang code to execute

- **Type**: code
- **Required**: Yes

# gameProperties

Game properties

- **Type**: object
- **Required**: No

## label

The label of the property

- **Type**: label
- **Required**: No

## type

The data type of the property

- **Type**: string
- **Required**: Yes

## default

The default value of the property

- **Type**: selfType
- **Required**: Yes

## min

The minimum value of the property

- **Type**: selfType
- **Required**: No

## max

The maximum value of the property

- **Type**: selfType
- **Required**: No

## options

If the type is 'option', these are the options to choose from

- **Type**: array
- **Required**: No

    - **Items**:
### label

The label of the option

- **Type**: label
- **Required**: Yes

### id

The ID of the option, which the game property will be set to when selected

- **Type**: string
- **Required**: Yes

# groupMenu

Settings for the group hamburger menu

- **Type**: object
- **Required**: No

## peekAtTopN

The number of cards to peek at the top of the group

- **Type**: array
- **Required**: No

    - **Items**:
## moveToGroupIds

The group IDs to provide as options to move the cards in the group to

- **Type**: array
- **Required**: No

    - **Items**:
## suppress

The options to suppress in the group menu

- **Type**: array
- **Required**: No

    - **Items**:
## options

Custom options to display in the group menu

- **Type**: array
- **Required**: Yes

    - **Items**:
### label

The label of the option

- **Type**: label
- **Required**: Yes

### actionList

The action list to call when the option is selected

- **Type**: actionList
- **Required**: Yes

# groupTypes

Group type difinitions. Any properties of a group type that are defined will be passed onto any groups that are given that type.

- **Type**: object
- **Required**: No

## label

The label of the group type

- **Type**: label
- **Required**: No

## tableLabel

The label of the group type in the table

- **Type**: label
- **Required**: No

## canHaveAttachments

Whether the group can have attachments

- **Type**: boolean
- **Required**: No

## shuffleOnLoad

Whether the group should be shuffled when loaded

- **Type**: boolean
- **Required**: No

## onCardEnter

Properties to apply to a card enters the group

- **Type**: object
- **Required**: No

## onCardLeave

Properties to apply to a card leaves the group

- **Type**: object
- **Required**: No

## menuOptions

Options to display in the group hamburger menu

- **Type**: array
- **Required**: No

    - **Items**:
### label

The label of the option

- **Type**: label
- **Required**: Yes

### actionList

The action list to call when the option is selected

- **Type**: actionList
- **Required**: Yes

# groups

Group definitions

- **Type**: object
- **Required**: Yes

## groupType

The type of the group

- **Type**: string
- **Required**: No

## label

The label of the group

- **Type**: label
- **Required**: Yes

## tableLabel

The label of the group in the table

- **Type**: label
- **Required**: No

## canHaveAttachments

Whether the group can have attachments

- **Type**: boolean
- **Required**: No

## shuffleOnLoad

Whether the group should be shuffled when loaded

- **Type**: boolean
- **Required**: No

## onCardEnter

Properties to apply to a card enters the group

- **Type**: object
- **Required**: No

## menuOptions

Options to display in the group hamburger menu

- **Type**: array
- **Required**: No

    - **Items**:
### label

The label of the option

- **Type**: label
- **Required**: Yes

### actionList

The action list to call when the option is selected

- **Type**: actionList
- **Required**: Yes

# hotkeys



- **Type**: object
- **Required**: No

## token

Hotkeys for tokens

- **Type**: array
- **Required**: No

    - **Items**:
### key

The key to press

- **Type**: string
- **Required**: Yes

### tokenType

The token type to spawn

- **Type**: string
- **Required**: Yes

### label

The label of the hotkey

- **Type**: label
- **Required**: Yes

## game

Hotkeys for game actions

- **Type**: array
- **Required**: No

    - **Items**:
### key

The key to press

- **Type**: string
- **Required**: Yes

### actionList

The action list to call when the key is pressed

- **Type**: actionList
- **Required**: Yes

### label

The label of the hotkey

- **Type**: label
- **Required**: Yes

## card

Hotkeys for cards

- **Type**: array
- **Required**: No

    - **Items**:
### key

The key to press

- **Type**: string
- **Required**: Yes

### actionList

The action list to call when the key is pressed

- **Type**: actionList
- **Required**: Yes

### label

The label of the hotkey

- **Type**: label
- **Required**: Yes

# labels

Labels used in the game

- **Type**: object
- **Required**: No

# layoutMenu

Layout menu options

- **Type**: array
- **Required**: Yes

  - **Items**:
## label

The label to display in the layout menu

- **Type**: label
- **Required**: Yes

## layoutId

The ID of the layout

- **Type**: string
- **Required**: Yes

## numPlayers

The number of players the layout supports

- **Type**: any
- **Required**: Yes

# layouts

Layout definitions

- **Type**: object
- **Required**: Yes

## postSetActionList

The action list to call after the layout is set

- **Type**: actionList
- **Required**: No

## cardSize

The size of the cards in the layout

- **Type**: float
- **Required**: Yes

## rowSpacing

The spacing between rows in the layout

- **Type**: float
- **Required**: Yes

## chat

Chat settings

- **Type**: object
- **Required**: Yes

### left

The left position of the chat

- **Type**: any
- **Required**: Yes

### top

The top position of the chat

- **Type**: any
- **Required**: Yes

### width

The width of the chat

- **Type**: any
- **Required**: Yes

### height

The height of the chat

- **Type**: any
- **Required**: Yes

## regions

Regions in the layout

- **Type**: object
- **Required**: Yes

### groupId

The group ID

- **Type**: groupId
- **Required**: Yes

### type

The type of the region

- **Type**: string
- **Required**: Yes

### direction

The direction of the region

- **Type**: string
- **Required**: No

### left

The left position of the region

- **Type**: any
- **Required**: Yes

### top

The top position of the region

- **Type**: any
- **Required**: Yes

### width

The width of the region

- **Type**: any
- **Required**: Yes

### height

The height of the region

- **Type**: any
- **Required**: Yes

### style

The style of the region

- **Type**: object
- **Required**: No

### layerIndex

The layer index of the region. Higher index regions are drawn on top of lower index regions.

- **Type**: integer
- **Required**: No

### hideTitle

Whether to hide the title of the region

- **Type**: boolean
- **Required**: No

### showMenu

Whether to show the hamburger menu for the region

- **Type**: boolean
- **Required**: No

### visible

Whether the region is visible

- **Type**: boolean
- **Required**: No

### cardSizeFactor

The scale factor of the card size in the region

- **Type**: float
- **Required**: No

### disableDroppableAttachments

Whether to disable dropping attachments on cards in the region

- **Type**: boolean
- **Required**: No

## tableButtons

Buttons to display on the table

- **Type**: object
- **Required**: No

### actionList

The action list to call when the button is clicked

- **Type**: actionList
- **Required**: Yes

### label

The label of the button

- **Type**: label
- **Required**: Yes

### left

The left position of the button

- **Type**: any
- **Required**: Yes

### top

The top position of the button

- **Type**: any
- **Required**: Yes

### width

The width of the button

- **Type**: any
- **Required**: Yes

### height

The height of the button

- **Type**: any
- **Required**: Yes

## textBoxes

Text boxes to display on the table

- **Type**: object
- **Required**: No

### left

The left position of the text box

- **Type**: any
- **Required**: Yes

### top

The top position of the text box

- **Type**: any
- **Required**: Yes

### width

The width of the text box

- **Type**: any
- **Required**: Yes

### height

The height of the text box

- **Type**: any
- **Required**: Yes

### visible

Whether the text box is visible

- **Type**: boolean
- **Required**: No

# phases

Phases of the game

- **Type**: object
- **Required**: No

## label

The label of the phase

- **Type**: label
- **Required**: Yes

## height

The screen height of the phase label

- **Type**: string
- **Required**: Yes

# phaseOrder

The order of the phases

- **Type**: array
- **Required**: No

  - **Items**:
# playerProperties

Player properties

- **Type**: object
- **Required**: Yes

## label

The label of the property

- **Type**: label
- **Required**: No

## type

The data type of the property

- **Type**: string
- **Required**: Yes

## default



- **Type**: selfType
- **Required**: Yes

## min



- **Type**: selfType
- **Required**: No

## max



- **Type**: selfType
- **Required**: No

## options



- **Type**: array
- **Required**: No

    - **Items**:
### label



- **Type**: label
- **Required**: Yes

### id



- **Type**: string
- **Required**: Yes

# pluginMenu



- **Type**: object
- **Required**: No

## options



- **Type**: array
- **Required**: No

    - **Items**:
### label



- **Type**: label
- **Required**: Yes

### actionList



- **Type**: actionList
- **Required**: Yes

# preBuiltDecks



- **Type**: object
- **Required**: No

## label



- **Type**: label
- **Required**: Yes

## cards



- **Type**: array
- **Required**: Yes

    - **Items**:
### databaseId



- **Type**: string
- **Required**: Yes

### quantity



- **Type**: integer
- **Required**: Yes

### loadGroupId



- **Type**: string
- **Required**: Yes

### left



- **Type**: any
- **Required**: No

### top



- **Type**: any
- **Required**: No

## preLoadActionList



- **Type**: actionList
- **Required**: No

## postLoadActionList



- **Type**: actionList
- **Required**: No

## hideFromSearch



- **Type**: boolean
- **Required**: No

# preferences



- **Type**: object
- **Required**: No

## game



- **Type**: array
- **Required**: No

    - **Items**:
## player



- **Type**: array
- **Required**: No

    - **Items**:
# prompts



- **Type**: object
- **Required**: No

## args



- **Type**: array
- **Required**: Yes

    - **Items**:
## message



- **Type**: any
- **Required**: Yes

## options



- **Type**: array
- **Required**: No

    - **Items**:
### label



- **Type**: label
- **Required**: Yes

### hotkey



- **Type**: string
- **Required**: No

### code



- **Type**: code
- **Required**: No

## optionsActionList



- **Type**: actionList
- **Required**: No

# saveGame



- **Type**: object
- **Required**: No

## metadata



- **Type**: object
- **Required**: No

# spawnExistingCardModal



- **Type**: object
- **Required**: Yes

## columnProperties



- **Type**: array
- **Required**: No

    - **Items**:
## loadGroupIds



- **Type**: array
- **Required**: No

    - **Items**:
# stepReminderRegex



- **Type**: array
- **Required**: No

  - **Items**:
## faceProperty



- **Type**: string
- **Required**: Yes

## regex



- **Type**: string
- **Required**: Yes

## stepId



- **Type**: string
- **Required**: Yes

# steps



- **Type**: object
- **Required**: No

## phaseId



- **Type**: string
- **Required**: Yes

## label



- **Type**: label
- **Required**: Yes

# stepOrder



- **Type**: array
- **Required**: No

  - **Items**:
# textBoxes



- **Type**: object
- **Required**: No

## content



- **Type**: any
- **Required**: Yes

# tokens



- **Type**: object
- **Required**: No

## label



- **Type**: label
- **Required**: Yes

## left



- **Type**: string
- **Required**: Yes

## top



- **Type**: string
- **Required**: Yes

## width



- **Type**: string
- **Required**: Yes

## height



- **Type**: string
- **Required**: Yes

## imageUrl



- **Type**: string
- **Required**: Yes

## canBeNegative



- **Type**: boolean
- **Required**: No

## hideLabel1



- **Type**: boolean
- **Required**: No

# topBarCounters



- **Type**: object
- **Required**: No

## shared



- **Type**: array
- **Required**: No

    - **Items**:
### label



- **Type**: label
- **Required**: Yes

### imageUrl



- **Type**: string
- **Required**: Yes

### gameProperty



- **Type**: string
- **Required**: Yes

## player



- **Type**: array
- **Required**: No

    - **Items**:
### label



- **Type**: label
- **Required**: Yes

### imageUrl



- **Type**: string
- **Required**: Yes

### playerProperty



- **Type**: string
- **Required**: Yes

# touchBar



- **Type**: array
- **Required**: No

  - **Items**:
# imageUrlPrefix

The prefix to add to image URLs

- **Type**: object
- **Required**: No

