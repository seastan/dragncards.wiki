### "ABILITY"

*Arguments*:
  1. `card_id`
  2. `side`

  Gets the card's databaseId and calls the ability DragnLang code as defined in `gameDef.automation.cards.<databaseId>.ability.<side>`

  *Returns*:
  (game state) The game state after executing the ability code.

---

### "ABORT"

*Arguments*:
  Any number of string arguments

  Aborts all game state changes performed during the current backend process and halts the further execution of the backend process.

  *Returns*:
  (game state) The game state as it was prior to the most recent backend process, with sting arguments concatenated as an error message.

---

### "ACTION_LIST"

*Arguments*:
  1. `actionListId` (string) or `actionList` (DragnLang code)

  If provided a string, gets the DragnLang code from `gameDef.actionLists`. Then evaluates that code.

  *Returns*:
  (any) The result of the DragnLang code.

---

### "ADD"

*Arguments*:
  1. `lhs` (number)
  2. `rhs` (number)

  Adds the two numbers together. If either number is null, it is treated as 0.

  *Returns*:
  (number) The result of the addition.

---

### "ADD_TEMP_TOKEN"

*Arguments*:
  1. `timing` ('step'|'phase'|'round')
  2. `cardId` (string)
  3. `tokenId` (string)
  4. `amount` (integer)

  Adds `amount` temporary token(s) to a card that will be removed the next time `timing` changes value during `NEXT_STEP` or `ADVANCE_TO_STEP`. Will not be removed if `SET` is used to change the game's `stepId` manually.

  The `amount` value can be negative to track temporary debuffs.

  *Returns*:
  (game state) The game state with the temporary token(s) added to the card.

  *Examples*:

  ```
  ["ADD_TEMP_TOKEN", "phase", "$ACTIVE_CARD_ID", "attack", 1]
  ```

---

### "ADVANCE_TO_STEP"

*Arguments*:
  1. `stepId` (string)

  Advances `$GAME.stepId` from its present value to `stepId`. Calls `SET` on each stepId in between to trigger automations.

  *Returns*:
  (game state) The game state with the step advanced to `stepId`.

---

### "AND"

*Arguments*:
  Any number of boolean arguments

  *Returns*:
  (boolean) The result of the 'AND' operation.

---

### "APPEND"

*Arguments*:
  1. `list1` (list)
  2. `val` (any)

  Appends `val` to `list1`. If the first list is null, it is treated as an empty list.

  *Returns*:
  (list) The result of the append operation.

---

### "ATTACH_CARD"

*Arguments*:
  1. `cardId` (string)
  2. `destCardId` (string)
  3. `options` (object, optional)

  Attaches the card with `cardId` to the card with `destCardId`.

    See `MOVE_CARD` for details on the `options` object.

  *Returns*:
  (game state) The game state with the card attached.

---

### "AT_INDEX"

*Arguments*:
  1. `list` (list)
  2. `index` (number)

  Returns the element at the given index in the list. If the list is null, it returns null.

  *Returns*:
  (any) The element at the given index in the list.

---

### "BASE64_DECODE"

*Arguments*:
  1. `inputString` (string)

  Decodes the given Base64 encoded (URL safe, without padding) inputString into a string.

  *Returns*:
  (string) The result of the operation.

---

### "BASE64_ENCODE"

*Arguments*:
  1. `inputString` (string)

  Encodes the given inputString into a Base64 encoded string (URL safe, without padding).

  *Returns*:
  (string) The result of the operation.

---

### "CALC"

*Arguments*:
  1. `string` (string)

  Evaluates the given string as a mathematical expression.

  *Returns*:
  (number) The result of the calculation.

  *Examples*:
  ```
  ["CALC", "1+1"] => 2
  ```
  ```
  ["CALC", "2*3"] => 6
  ```
  ```
  ["CALC", "4/(2^3)"] => 0.5
  ```

---

### "CHOOSE_N"

*Arguments*:
  1. `list` (list)
  2. `n` (integer)

  Returns a random selection of `n` elements of `list`, without replacement. If `n` is greater than the length of `list`, it returns the entire list in a random order.

  *Returns*:
  (list) The random sublist.

---

### "CONCAT_LISTS"

*Arguments*:
  1. `list1` (list)
  2. `list2` (list)

  Concatenates `list1` and `list2`. If a list is null, it is treated as an empty list.

  *Returns*:
  (list) The result of the CONCAT_LISTS operation.

---

### "COND"

*Arguments*:
  Any number of pairs of booleans and DragnLang code blocks

  *Returns*:
  (any) The result of the DragnLang code block after the first true boolean. If no boolean is true, returns the game state.

  *Example*:
  ```
  ["COND",
    ["FALSE"],
    ["LOG", "This will not get logged"],
    ["TRUE"]
    ["LOG", "This will get logged"]
  ]
  ```
  ```
  ["COND",
    ["TRUE"],
    ["LOG", "This will not logged"],
    ["TRUE"]
    ["LOG", "This will not get logged"]
  ]
  ```
  ```
  ["COND",
    ["FALSE"],
    ["LOG", "This will not get logged"],
    ["FALSE"]
    ["LOG", "This will not get logged"]
  ]
  ```
  ```
  ["COND",
      ["LESS_THAN", ["LENGTH", "$GAME.groupById.player1Deck.stackIds"], 5],
      ["LOG", "player1 has less than 5 cards in their deck"],
      ["TRUE"],
      ["LOG", "player1 has 5 or more cards in their deck"]
  ]
  ```
  ```
  ["COND",
      ["LESS_THAN", "$GAME.cardById.$ACTIVE_CARD_ID.tokens.damage", 3],
      ["LOG", "{{$ACTIVE_CARD.currentFace.name}} has less than 3 damage tokens"],
      ["LESS_THAN", "$GAME.cardById.$ACTIVE_CARD_ID.tokens.damage", 6],
      [
        ["LOG", "{{$ACTIVE_CARD.currentFace.name}} has 3 or more damage tokens"],
        ["LOG", "{{$ACTIVE_CARD.currentFace.name}} has less than 6 damage tokens"],
      ]
      true,
      ["LOG", "{{$ACTIVE_CARD.currentFace.name}} has 6 or more damage tokens"]
  ]
  ```
  ```
  ["COND",
      ["LESS_THAN", "$GAME.roundNumber", 1],
      ["LOG", "It is the first round of the game."]
  ]
  ```

---

### "CURRENT_TIME"

*Arguments*:
  none
  Returns the current time in milliseconds since the epoch (January 1, 1970).
  *Returns*:
  (number) The current time in milliseconds since the epoch.

---

### "DECREASE_VAL"

*Arguments*:
  1. `path` (string of keys separated by `/`)
  2. `delta` (number)

  Decreases the value at the `path` by the `delta`. If the current value at `path` is `null`, it is treated as `0`.

  This function calls the `SET` function under the hood, so it will trigger automations listening to `path`.

  *Returns*:
  (game state) The game state with the value at `path` decreased by `delta`.

  *Examples*:

  Decrease the number of damage tokens on the active card by 5:
  ```
  ["DECREASE_VAL", "/cardById/$ACTIVE_CARD_ID/tokens/damage", 5]
  ```

---

### "DECREASE_VAR"

*Arguments*:
  1. `varName` (string starting with `$`)
  2. `delta` (number)

  Decreases the value of the variable with the given name by the given delta. If the current value of the variable is `null`, it is treated as `0`.

  *Returns*:
  (game state) The updated game state.

---

### "DEFINE"

*Arguments*:
  1. `varName` (string starting with `$`)
  2. `value` (any)

  Defines a global variable with the given name and value. If the variable already exists, it is overwritten. The variable persists across scopes and erased at the end of the backend process.

  *Returns*:
  (game state) The game state with the variable with the given name defined with the given value.

---

### "DEFINED"

*Arguments*:
  1. `varName` (string starting with `$`)

  Returns `true` if the variable with the given name is defined, `false` otherwise. If the variable's value is `null` it is considered undefined.

  *Returns*:
  (boolean) The result of the check.

---

### "DELETE_CARD"

*Arguments*:
  1. `cardId` (string)

  Deletes the card with `cardId` from the game state. If the card is the only card in its stack, the stack is also deleted.

  *Returns*:
  (game state) The game state with the card deleted.

---

### "DIVIDE"

*Arguments*:
  1. `dividend` (number)
  2. `divisor` (number)

  Divides the `dividend` by the `divisor`. If either number is `null`, it is treated as `0`. If the divisor is `0`, the result is `null`.

  *Returns*:
  (number | null) The result of the division.

---

### "DRAW_CARD"

*Arguments*:
  1. `num` (number) (optional, defaults to 1)
  2. `playerI` (string) (optional)

  Draws `num` cards from the `playerI`'s deck to their hand. If `playerI` is not provided, it defaults to the current player. This function requires that you have groups named `playerIDeck` and `playerIHand` for `I = 1, 2, ... gameDef.maxplayers`.

  *Returns*:
  (game state) The game state with the cards drawn.

---

### "EQUAL"

*Arguments*:
  1. `lhs` (any)
  2. `rhs` (any)

  Compares the two values for equality.

  *Returns*:
  (boolean) The result of the comparison.

  *Examples*:
  ```
  ["EQUAL", 1, 1] -> true
  ["EQUAL", 1, 2] -> false
  ["EQUAL", "a", "a"] -> true
  ["EQUAL", "a", "b"] -> false
  ["EQUAL", null, null] -> true
  ["EQUAL", null, 1] -> false
  ["EQUAL", "$GAME.firstPlayer", "player1"] -> true if the first player is "player1"
  ```

---

### "ERROR"

*Arguments*:
  1. `message` (string)

  Adds an error message to the log.

  *Returns*:
  (game state) The game state with the error message added to the log.

---

### "EXTRACT_TAG"

*Arguments*:
  1. `html` (string) - The HTML content to parse
  2. `tag_name` (string) - The tag name to extract (e.g., "script", "div")
  3. `id` (string) - The ID attribute value to match (e.g., "__NEXT_DATA__")

  Extracts the text content from an HTML tag with a specific ID.
  Useful for extracting embedded JSON data from script tags.

  *Returns*:
  (string) The text content inside the tag, or nil if not found.

  *Example*:
  ```
  ["EXTRACT_TAG", $HTML, "script", "__NEXT_DATA__"]
  ```

---

### "FACEUP_NAME_FROM_CARD_ID"

*Arguments*:
  1. `cardId` (string)

  Gets the name of the faceup side of card `cardId`.

  *Returns*:
  (string) The name of the faceup side of card `cardId`.

  *Example*
  ```
  ["LOG", "$ALIAS_N", " added 1 damage token to ", ["FACEUP_NAME_FROM_CARD_ID", "$CARD_ID"]]
  ```

---

### "FACEUP_NAME_FROM_STACK_ID"

*Arguments*:
  1. `stackId` (string)

  Gets the name of the faceup side of the card on the top of the stack with `stackId`.

  *Returns*:
  (string) The name of the faceup side of the card on the top of the stack with `stackId`.

---

### "FADE_TEXT_CARD"

*Arguments*:
  1. `cardId` (string or list of strings) - card id(s) to display text on
  2. `label` (string) - the text to display
  3. `duration` (number, optional) - how long the text stays on screen, in seconds

  Displays fading text on top of the specified card(s). The text will fade in,
  hold for `duration` seconds, then fade out.
  If `duration` is not given, the engine's default hold time is used.
  If `duration` is -1, the text stays on screen until the next fade text message
  for that card replaces it.

  *Returns*:
  (game state) The updated game state with the fade text added.

  *Examples*:

  Display "+2 Attack" on a specific card:
  ```
  ["FADE_TEXT_CARD", "$cardId", "+2 Attack"]
  ```

  Display "Exhausted" on multiple cards:
  ```
  ["FADE_TEXT_CARD", ["card1", "card2", "card3"], "Exhausted"]
  ```

  Display "+2 Attack" for 3 seconds:
  ```
  ["FADE_TEXT_CARD", "$cardId", "+2 Attack", 3]
  ```

  Display "Targeted" until the next message replaces it:
  ```
  ["FADE_TEXT_CARD", "$cardId", "Targeted", -1]
  ```

---

### "FADE_TEXT_GAME"

*Arguments*:
  1. `label` (string) - the text to display
  2. `duration` (number, optional) - how long the text stays on screen, in seconds

  Displays fading text in the center of the screen for all players in the game.
  This is a convenience function that internally calls FADE_TEXT_PLAYER with $PLAYER_ORDER.
  The text will fade in, hold for `duration` seconds, then fade out.
  If `duration` is not given, the engine's default hold time is used.
  If `duration` is -1, the text stays on screen until the next fade text message
  replaces it.

  *Returns*:
  (game state) The updated game state with the fade text added for all players.

  *Examples*:

  Display "Game Started!" to all players:
  ```
  ["FADE_TEXT_GAME", "Game Started!"]
  ```

  Display phase transition to all players:
  ```
  ["FADE_TEXT_GAME", "Draw Phase"]
  ```

  Display with token:
  ```
  ["FADE_TEXT_GAME", "All players gain token:resource"]
  ```

  Display "Game Started!" for 4 seconds:
  ```
  ["FADE_TEXT_GAME", "Game Started!", 4]
  ```

  Display "Draw Phase" until the next message replaces it:
  ```
  ["FADE_TEXT_GAME", "Draw Phase", -1]
  ```

---

### "FADE_TEXT_PLAYER"

*Arguments*:
  1. `playerI` (string or list of strings) - player(s) to display text to (e.g., "player1")
  2. `label` (string) - the text to display
  3. `duration` (number, optional) - how long the text stays on screen, in seconds

  Displays fading text in the center of the screen for the specified player(s).
  The text will fade in, hold for `duration` seconds, then fade out.
  If `duration` is not given, the engine's default hold time is used.
  If `duration` is -1, the text stays on screen until the next fade text message
  for that player replaces it.

  *Returns*:
  (game state) The updated game state with the fade text added.

  *Examples*:

  Display "Your Turn!" to player1:
  ```
  ["FADE_TEXT_PLAYER", "player1", "Your Turn!"]
  ```

  Display "Draw Phase" to all players:
  ```
  ["FADE_TEXT_PLAYER", ["player1", "player2", "player3"], "Draw Phase"]
  ```

  Display to the triggering player:
  ```
  ["FADE_TEXT_PLAYER", "$PLAYER_N", "You gained a token:resource"]
  ```

  Display "Take your time" to player1 for 5 seconds:
  ```
  ["FADE_TEXT_PLAYER", "player1", "Take your time", 5]
  ```

  Display "Waiting for other players" to player1 until the next message replaces it:
  ```
  ["FADE_TEXT_PLAYER", "player1", "Waiting for other players", -1]
  ```

---

### "FALSE"

*Arguments*:
  None

  *Returns*:
  `false`

  *Examples*:

  ```
  ["COND",
    ["FALSE"],
    ["LOG", "This will not get logged"],
    ["TRUE"]
    ["LOG", "This will get logged"]
  ]
  ```

---

### "FILTER_CARDS"

*Arguments*:
  1. `varName` (string starting with `$`)
  2. `condition` (DragnLang code)

  Filters the cards in the game by the given condition. `varName` is the name of the variable that will be assigned to each card when `condition` is evaluated.

  *Returns*:
  (list) The cards in the game that match the condition.

  *Example*:
  ```
  [
    ["VAR", "$SELECTED_CARDS",
      ["FILTER_CARDS",
        "$CARD",
        ["AND",
          ["EQUAL", "$CARD.type", "Hero"],
          ["EQUAL", "$CARD.controller", "player1"]
        ]
      ]
    ],
    ["FOR_EACH_VAL", "$SELECTED_CARD", "$SELECTED_CARDS", [
      ["LOG", "{{$ALIAS_N}} targeted {{$SELECTED_CARD.currentFace.name}}."],
      ["SET", "/cardById/{{$SELECTED_CARD.id}}/targeting/$PLAYER_N", true]
    ]]
  ]
  ```

---

### "FORMAT"

*Arguments*:
  1. `formatString` (string)
  2. Any number of arguments

  Returns a formatted string using `formatString` and additional arguments converted using the `INSPECT` operation.

  Placeholders to insert additional arguments are in the `{index}` format, for example `{0}`. Hint for the `INSPECT` operation can be provided after a colon, for example `{0:A}`.

  `formatString` can contain label references (starting with `id:`), and they will be resolved first in default language (see `LANGUAGE`). Only a subset of characters is supported in label ids, and these are letters `A-Za-z`, digits `0-9`, and underscore `_`. Nesting label references within labels is not supported. A label reference can optionally contain an argument placeholder after a hyphen (without a hint), which will be used to determine plural index (see `PLURAL_INDEX` and `LABEL`) of the label, and whose integer representation will be used to replace `#` placeholder in that label's contents.

  *Returns*:
  (string) The result of the operation.

  *Examples*:

  Direct usage:
  ```
  ["FORMAT", "{0} = {0}", 2]
  ```
  returns `"2 = 2"`.

  Hints (returns number of stacks in player1Hand group):
  ```
  ["FORMAT", "{0:INT} card{0:S} in {0}.", "player1Hand"]
  ```
  returns, for example, `"2 cards in Player 1 Hand."`.

  Simple label replacement:
  ```
  ["FORMAT", "id:someLabel", 2]
  ```
  with label
  ```
  "someLabel": {
    "English": "{0} = {0}"
  }
  ```
  returns `"2 = 2"`.

  Advanced label replacement:
  ```
  ["FORMAT", "id:someLabel-{0}", "player1Hand"]
  ```
  with labels
  ```
  "someLabel": {
    "English-0": "# card in {0}.",
    "English-1": "# cards in {0}."
  }
  ```
  returns, for example, `"2 cards in Player 1 Hand."`.


  Missing label:
  ```
  ["FORMAT", "id:missing-{0}", "player1Hand"]
  ```
  returns, `"missing.English-0"`.

---

### "FOR_EACH_KEY_VAL"

*Arguments*:
  1. `keyName` (string starting with $)
  2. `valName` (string starting with $)
  3. `obj` (object)
  4. `function` (actionList)

  Iterates over the key-value pairs of an object, assigning the key to `keyName` and the value to `valName`.

  *Returns*:
  (any) The result of the successive calling of the function on each key-value pair.

  *Examples*:

  Log the name of each card in the game:
  ```
  [
    ["FOR_EACH_KEY_VAL", "$CARD_ID", "$CARD", "$GAME.cardById, [
      ["LOG", "{{$CARD_ID}}: {{$CARD.currentFace.name}}"]
    ]
  ]
  ```

  Readies any cards that are rotated 90 degrees:
  ```
  [
    ["FOR_EACH_KEY_VAL", "$CARD_ID", "$CARD", "$GAME.cardById, [
      ["COND",
        ["EQUAL", ["VAR", "$CARD.rotation"], 90],
        [
          ["LOG", "{{$ALIAS_N}} readied {{$CARD.currentFace.name}}."],
          ["SET", "/cardById/{{$CARD_ID}}/rotation", 0]
        ]
      ]
    ]
  ]
  ```

---

### "FOR_EACH_START_STOP_STEP"

*Arguments*:
  1. `varName` (string starting with `$`)
  2. `start` (number)
  3. `stop` (number)
  4. `step` (number)
  5. `function` (DragnLang code)

  Iterates over the numbers from `start` to `stop - 1`, incrementing by step each time. Assigns the current number to `varName`.

  *Returns*:
  (any) The result of the successive calling of `function` with each number assigned to `varName`.

  *Example*:
  ```
  [
    ["FOR_EACH_START_STOP_STEP", "$I", 0, 10, 1, [
      ["LOG", "{{$I}}"]
    ]
  ]
  ```
  ```
  [
    ["FOR_EACH_START_STOP_STEP", "$I", 1, 10, 2, [
      ["VAR", "$PLAYER_I", "player{{$I}}"],
      ["LOG", ["GET_ALIAS", "$PLAYER_I"], " is an odd numbered player."]
    ]
  ]
  ```

---

### "FOR_EACH_VAL"

*Arguments*:
  1. `valName` (string starting with $)
  2. `list` (list | set)
  3. `function` (DragnLang code)

  Iterates over the values in `list`, assigning each value to `valName`.

  *Returns*:
  (any) The result of the successive calling of `function` with each value assigned to `valName`.

  *Example*:
  ```
  [
    ["FOR_EACH_VAL", "$CARD", "$GAME.groupById.player1Deck.parentCards, [
      ["LOG", "{{$CARD.currentFace.name}} is in {{$GAME.groupById.player1Deck.label}}."]
    ]
  ]
  ```

---

### "FUNCTION"

*Arguments*:
  First argument: function_name (string, all caps)
  Next N arguments: the names of the new function arguments (string starting with $)
  Last argument: code (actionList)

  Defines a new function with the given name, arguments, and code. The function name must be all caps. The new function will persist across backend processes and can be called from any actionList or scope.

  It is recommended that you define all functions in advance in gameDef.functions rather than using this built-in function.

  *Returns*:
  (game state) The game state with the new function defined.

  *Examples*:

  ```
  [
    ["FUNCTION", "MY_FUNCTION", "$ARG1", "$ARG2", [
      ["LOG", "{{$ARG1}} and {{$ARG2}}"]
    ],
    ["MY_FUNCTION", "Hello", "World"]
  ]
  ```

---

### "GET"

*Arguments*:
  1. `keyList` (list)

  Returns the value at the given `keyList` in the game state. Not commonly used due to the more convenient dot syntax.

  *Returns*:
  (any) The value.

  *Examples*:
  ```
  ["GET", ["cardById", "$ACTIVE_CARD_ID", "controller"]]
  ```
  This is equivalent to:
  ```
  "$GAME.cardById.$ACTIVE_CARD_ID.controller"
  ```

---

### "GET_ALIAS"

*Arguments*:
  1. `playerI` (a string such as "player1" or "player2")

  *Returns*:
  (string) The alias corresponding to `playerI`.

---

### "GET_CARD"

*Arguments*:
  1. `groupId` (string)
  2. `stackIndex` (number)
  3. `cardIndex` (number)

  Returns the card at the given `cardIndex` in the stack with the given `groupId` and `stackIndex`. If the stack is null, it returns null.

  *Returns*:
  (card) The card.

---

### "GET_CARD_ID"

*Arguments*:
  1. `groupId` (string)
  2. `stackIndex` (number)
  3. `cardIndex` (number)

  Returns the card id at the given `cardIndex` in the stack with the given `groupId` and `stackIndex`. If the stack is null, it returns null.

  *Returns*:
  (string) The card id at the given index in the stack.

  *Examples*

  To get the top card id of your deck:
  ```
  ["GET_CARD_ID", "{{$PLAYER_N}}Deck", 0, 0]
  ```

  This is equivalent to:
  ```
  [
    ["VAR", "$TOP_STACK_ID", "$GAME.groupById.{{$PLAYER_N}}Deck.stackIds.[0]"],
    "$GAME.stackById.$TOP_STACK_ID.cardIds.[0]"
  ]
  ```
  or:
  ```
  "$GAME.groupById.{{$PLAYER_N}}Deck.parentCardIds.[0]"
  ```

---

### "GET_INDEX"

*Arguments*:
  1. list (list)
  2. value (number)

  *Returns*:
  (number) The index of the first occurrence of the given `value` in `list`.

---

### "GET_LOAD_LIST"

*Arguments*:
  1. `loadListId` (string)

  Takes either the id of a pre-built deck to load (must be present in `gameDef.preBuiltDecks`) and returns a load list.
  The returned list can be manipulated before being passed to `LOAD_CARDS`.

  *Returns*:
  (list) The game with the cards from the pre-built deck loaded.

  *Examples*:

  Get the load list for `starterDeck`:
  ```
  ["GET_LOAD_LIST", "starterDeck"]
  ```

  Example return value:
  ```
  [
    %{"databaseId" => "da365fcc-385e-4824-901a-30381b769561", "loadGroupId" => "player1Deck", "quantity" => 1},
    %{"databaseId" => "4c4cccd3-576a-41f1-8b6c-ba11b4cc3d4b", "loadGroupId" => "player1Play1", "quantity" => 1}
  ]
  ```

  Load a random card from the `starterDeck`:
  ```
  ["LOAD_CARDS", ["CHOOSE_N", ["GET_LOAD_LIST", "starterDeck"], 1]]
  ```

---

### "GET_STACK_ID"

*Arguments*:
  1. `groupId` (string)
  2. `stackIndex` (number)

  Returns the stack id at the given `stackIndex` in the group with the given `groupId`. If the group is null, it returns null.

  *Returns*:
  (string) The stack id at the given index in the group.

  *Examples*

  To get the leftmost stack id in your play area (supposing it's a group with the id 'player1PlayArea'):
  ```
  ["GET_STACK_ID", "playArea", 0]
  ```
  This is equivalent to:
  ```
  "$GAME.groupById.playArea.stackIds.[0]"
  ```

---

### "GREATER_EQUAL"

*Arguments*:
  1. `lhs` (number)
  2. `rhs` (number)

  *Returns*:
  (boolean) The result of the `>=` operation. Null values are treated as `0`.

  *Examples*:
  ```
  ["GREATER_EQUAL", 5, 5] => true
  ["GREATER_EQUAL", 5, 4] => true
  ["GREATER_EQUAL", 5, 6] => false
  ["GREATER_EQUAL", 5, null] => false
  ["GREATER_EQUAL", null, 5] => false
  ["GREATER_EQUAL", null, null] => true
  ```

---

### "GREATER_THAN"

*Arguments*:
  1. `lhs` (number)
  2. `rhs` (number)

  *Returns*:
  (boolean) The result of the `>` operation. Null values are treated as `0`.

  *Examples*:
  ```
  ["GREATER_THAN", 5, 5] => false
  ["GREATER_THAN", 5, 4] => true
  ["GREATER_THAN", 5, 6] => false
  ["GREATER_THAN", 5, null] => true
  ["GREATER_THAN", null, 5] => false
  ["GREATER_THAN", null, null] => false
  ```

---

### "GROUP_EMPTY"

*Arguments*:
  1. `groupId` (string)

  *Returns*:
  (boolean) True if the group is empty, false otherwise.

---

### "GROUP_NOT_EMPTY"

*Arguments*:
  1. `groupId` (string)

  *Returns*:
  (boolean) True if the group is not empty, false otherwise.

---

### "INCREASE_VAL"

*Arguments*:
  1. `path` (string of keys separated by `/`)
  2. `delta` (number)

  Increases the value at the `path` by the `delta`. If the current value at `path` is `null`, it is treated as `0`.

  This function calls the `SET` function under the hood, so it will trigger automations listening to `path`.

  *Returns*:
  (game state) The game state with the value at `path` increased by `delta`.

  *Examples*:

  Increase the number of damage tokens on the active card by 5:
  ```
  ["DECREASE_VAL", "/cardById/$ACTIVE_CARD_ID/tokens/damage", 5]
  ```

---

### "INCREASE_VAR"

*Arguments*:
  1. `varName` (string starting with `$`)
  2. `delta` (number)

  Increases the value of the variable with the given name by the given delta. If the current value of the variable is `null`, it is treated as `0`.

  *Returns*:
  (game state) The game state with the value of the variable with the given name increased by the given delta.

---

### "INDEX_OF"

*Arguments*:
  1. `inputString` (string)
  2. `subString` (string)

  Finds the index at which the given subString starts in inputString. If subString is not present, returns -1.

  *Returns*:
  (integer) The result of the operation.

---

### "INSPECT"

*Arguments*:
  1. `input` (anything)
  2. `hintString` (string, optional)

  Returns best-effort string representation of `input`.

  Recognizes the same types as `TYPE_OF` operation.

  For faces returns their `name`. For cards/cardIds returns the `name` of their `currentFace` (or side A `name`, if `currentFace` is not set). For groups/groupIds returns their `label`. For players/playerIds returns their alias obtained using `GET_ALIAS`. For the game returns its `pluginName` alongside `pluginId` and `pluginVersion`. Lists are enclosed in `()`, their individual elements are also converted using this method and separated using `, `. Sets are enclosed in `<()>`, their individual elements are also converted using this method and separated using `, `.

  Uses the following labels for default/missing values: `id:null`, `id:true`, `id:false`, `id:face`, `id:card`, `id:group`, `id:player`, `id:plugin`, `id:object`, `id:unknown`.

  `hint` can be used to change the representation returned. `INT` forces the operation to return integer representation of input (see `INSPECT_INT`) as string. `S` returns `"s"` when integer representation of input is different than 1, otherwise an empty string (simple plurals for English language). For cards/cardIds `hint` can be a face designator. If it's valid, then the `name` of that face will be returned instead of the default one.

  *Returns*:
  (string) The result of the operation.

---

### "INSPECT_INT"

*Arguments*:
  1. `input` (anything)

  Returns best-effort integer representation of `input`.

  Recognizes the same types as `TYPE_OF` operation.

  For `null`, `false`, or unknowns returns 0. For `true`, cardIds, playerIds, or objects (except groups) returns 1. For floats returns their rounded and truncated value. For strings tries to interpret them as floats or integers, otherwise returns their length. For groups/groupIds returns the length of their `stackIds` list. For lists and sets returns their length. Integer values are returned as-is.

  *Returns*:
  (integer) The result of the operation.

---

### "IN_LIST"

*Arguments*:
  1. `list` (list)
  2. `member` (any)

  *Returns*:
  (boolean) `true` if the member is in the list, `false` otherwise.

---

### "IN_STRING"

*Arguments*:
  1. `container` (string)
  2. `containee` (string)

  *Returns*:
  (boolean) `true` if `containee` is a substring of `container`, `false` otherwise. If `container == containee`, it returns `true`.

---

### "JOIN_LIST"

*Arguments*:
  1. `inputList` (list)
  2. `separatorString` (string)

  Joins the given inputList into a string using separatorString as a separator.

  *Returns*:
  (string) The result of the operation.

---

### "JOIN_STRING"

*Arguments*:
  1. `left` (string)
  2. `right` (string)

  Concatenates the two strings together. If either string is null, it is treated as an empty string.

  *Returns*:
  (string) The result of the concatenation.

---

### "LABEL"

*Arguments*:
  1. `labelId` (string)
  2. `languageString` (string, optional)
  3. `pluralIndex` (integer, optional)

  Returns the contents of a label for given `labelId`, `languageString`, and `pluralIndex`. If such label cannot be found returns its "technical" key as placeholder.

  This operation handles `labelId` with or without the `"id:"` prefix. It is also able to fall back from a `pluralIndex` version to one without it, in case the first is missing. In addition, it is able to fall back from any language version to English, in case the first is missing. Since plural indices are not compatible between languages the order of fall back is `labelId.languageString-pluralIndex` to `labelId.languageString` to `labelId.English`.

  *Returns*:
  (string) The result of the operation.

---

### "LANGUAGE"

*Arguments*:
  1. `languageString` (string, optional)

  Returns either `languageString` (if it's one of supported languages), `$GAME.options.language` (if it's one of supported languages), or `English`.

  Supported languages: Arabic, Bahasa Indonesian, Belarusian, Brazilian Portuguese, Bulgarian, Croatian, Czech, Danish, Dutch, English, Esperanto, Estonian, Faroese, Finnish, French, German, Greek, Hebrew, Hungarian, Irish, Italian, Japanese, Korean, Latvian, Lithuanian, Norwegian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swedish, Thai, Turkish, Ukrainian, Vietnamese.

  *Returns*:
  (string) The result of the operation.

---

### "LENGTH"

*Arguments*:
  1. `stringOrList` (string | list | set | object)

  *Returns*:
  (number) The length of the string, list, set, or object.

---

### "LESS_EQUAL"

*Arguments*:
  1. `lhs` (number)
  2. `rhs` (number)

  *Returns*:
  (boolean) The result of the `<=` operation. Null values are treated as `0`.

  *Examples*:
  ```
  ["LESS_EQUAL", 5, 5] => true
  ["LESS_EQUAL", 5, 4] => false
  ["LESS_EQUAL", 5, 6] => true
  ["LESS_EQUAL", 5, null] => false
  ["LESS_EQUAL", null, 5] => true
  ["LESS_EQUAL", null, null] => true
  ```

---

### "LESS_THAN"

*Arguments*:
  1. `lhs` (number)
  2. `rhs` (number)

  *Returns*:
  (boolean) The result of the `<` operation. Null values are treated as `0`.

  *Examples*:
  ```
  ["LESS_THAN", 5, 5] => false
  ["LESS_THAN", 5, 4] => false
  ["LESS_THAN", 5, 6] => true
  ["LESS_THAN", 5, null] => false
  ["LESS_THAN", null, 5] => true
  ["LESS_THAN", null, null] => false
  ```

---

### "LIST"

*Arguments*:
  Any number of arguments

  In DragnLang, the 'LIST' operation is used to create a list of values. For example:
  ```
  ["VAR", "$MY_LIST", ["LIST", 1, 2, 3]]
  ```
  Will assign the value `[1, 2, 3]` to the variable `$MY_LIST`. The reason we cannot do:
  ```
  ["VAR", "$MY_LIST", [1, 2, 3]]
  ```
  Is because DragnLang is a lisp-like language, and the first element following each `[` is the operation to be performed.
  So this would likely crash because it would attempt to call the function `1` with the arguments `2` and `3` and assign the result to `$MY_LIST`, which is not what we want.

  *Returns*:
  (list) A list containing the results of evaluating each argument.

  *Examples*:
  ```
  [
    ["VAR", "$MY_LIST", ["LIST", 1, 2, 3]],
    ["FOR_EACH_VAL", "$VAL", "$MY_LIST", ["LOG", "$VAL"]]
  ]
  ```

---

### "LIST_DELETE_AT"

*Arguments*:
  1. `list` (list)
  2. `index` (integer)

  Removes value at `index` in `list`. Negative `index` indicates an offset from the end of the `list`. If `index` is out of bounds, the original `list` is returned.

  *Returns*:
  (list) The updated list.

---

### "LIST_INSERT_AT"

*Arguments*:
  1. `list` (list)
  2. `index` (integer)
  3. `value` (any)

  Inserts `value` into `list` at `index`. Note that `index` is capped at `list` length. Negative `index` indicates an offset from the end of the `list`.

  *Returns*:
  (list) The updated list.

---

### "LIST_REPLACE_AT"

*Arguments*:
  1. `list` (list)
  2. `index` (integer)
  3. `value` (any)

  Replaces current value at `index` in `list` with `value`. Negative `index` indicates an offset from the end of the `list`. If `index` is out of bounds, the original `list` is returned.

  *Returns*:
  (list) The updated list.

---

### "LOAD_CARDS"

*Arguments*:
  1. `loadListId` (string) or `loadList` (list)

  Takes either the id of a pre-built deck to load (must be present in `gameDef.preBuiltDecks`) or a raw load list.

  *Returns*:
  (game state) The game with the cards from the pre-built deck loaded.

  *Examples*:

  Load a pre-built deck with the id `starterDeck`:
  ```
  ["LOAD_CARDS", "starterDeck"]
  ```

  Load a raw list of cards:
  ```
  ["LOAD_CARDS",
    ["LIST",
      {"databaseId": "da365fcc-385e-4824-901a-30381b769561", "loadGroupId": "player1Deck", "quantity": 1},
      {"databaseId": "4c4cccd3-576a-41f1-8b6c-ba11b4cc3d4b", "loadGroupId": "player1Play1", "quantity": 1}
    ]
  ]
  ```

---

### "LOG"

*Arguments*:
  Any number of string arguments.

  Concatenates all messages and adds them as a line in the log.

  *Returns*:
  (game state) The game state with the messages added to the log.

  *Example*:
  ```
  [
    ["LOG", "$ALIAS_N", " added 1 damage token to ", "$ACTIVE_CARD.currentFace.name"],
    ["INCREASE_VAL", "/cardById/$ACTIVE_CARD_ID/currentFace/tokens/damage", 1]
  ]
  ```
  It is often more convenient to write logs as a single string using the `{{}}` syntax. The following example is equivalent to the previous one:
  ```
  [
    ["LOG", "{{$ALIAS_N}} added 1 damage token to {{$ACTIVE_CARD.currentFace.name}}"],
    ["INCREASE_VAL", "/cardById/$ACTIVE_CARD_ID/currentFace/tokens/damage", 1]
  ]
  ```

  *Rich text tokens*:

  Log messages support inline images, card hover links, and hyperlinks via embedded tokens. Tokens are separated from surrounding text by whitespace. All URLs must use `http` or `https`.

  | Token | Example | Renders as |
  |-------|---------|------------|
  | `img:<url>` | `img:https://example.com/icon.png` | Inline image at default height (2dvh) |
  | `img:<url>:<size>` | `img:https://example.com/icon.png:5` | Inline image at 5dvh height |
  | `img:cardDbId:<dbId>` | `img:cardDbId:01001` | Card image from the card DB, side A, default height |
  | `img:cardDbId:<dbId>:<side>` | `img:cardDbId:01001:B` | Card image from the card DB, specified side |
  | `img:cardDbId:<dbId>:<side>:<size>` | `img:cardDbId:01001:A:4` | Card image from the card DB, specified side and height |
  | `img:cardId:<id>` | `img:cardId:{{$ACTIVE_CARD_ID}}` | Card image from the game state, side A, default height |
  | `img:cardId:<id>:<side>` | `img:cardId:{{$ACTIVE_CARD_ID}}:B` | Card image from the game state, specified side |
  | `img:cardId:<id>:<side>:<size>` | `img:cardId:{{$ACTIVE_CARD_ID}}:A:4` | Card image from the game state, specified side and height |
  | `link:<url>` | `link:https://ringsdb.com` | Clickable hyperlink (URL as label) |
  | `link:<url>:<label>` | `link:https://ringsdb.com:RingsDB` | Clickable hyperlink with custom label |
  | `link:cardId:<id>` | `link:cardId:{{$ACTIVE_CARD_ID}}` | Card name as hoverable link; hover shows card image (side A) |
  | `link:cardId:<id>:<side>` | `link:cardId:{{$ACTIVE_CARD_ID}}:B` | Same but shows the specified side |
  | `link:cardDbId:<dbId>` | `link:cardDbId:01001` | Same as `link:cardId` but looks up by card DB id |
  | `link:cardDbId:<dbId>:<side>` | `link:cardDbId:01001:B` | Same with explicit side |

  *Example*:
  ```
  ["LOG", "{{$ALIAS_N}} played link:cardId:{{$ACTIVE_CARD_ID}} from their hand."]
  ```

  These tokens also work in prompt messages and option labels (see PROMPT).

---

### "LOGF"

*Arguments*:
  1. `formatString` (string)
  2. Any number of arguments

  Combines a call to `FORMAT` operation with a call to `LOG` operation.

  *Returns*:
  (game state) The game state with the message added to the log.

---

### "LOG_DEV"

*Arguments*:
  1. `value` (any)

  Logs `value` to the console. Only for local development purposes.

  *Returns*:
  (game state) The game state.

---

### "LOOK_AT"

*Arguments*:
  1. `playerI` (string like "player1")
  2. `groupId` (string)
  3. `topN` (number)
  4. `visibility` (boolean)

  Opens up the browse window for the given player, and sets the visibility of the top N cards in the group to the given value.

  To show all cards in the group, set `topN` to `-1`.

  To hide the browse window and hide the cards from the player, see `STOP_LOOKING`.

  *Returns*:
  (game state) The game state with the specified browse window opened.

  *Examples*:

  Look at the top 5 cards of group `$MY_GROUP_ID`:
  ```
  [
    ["LOG", "{{$ALIAS_N}} is looking at the top 5 cards of {{/groupById/$MY_GROUP_ID/label}}."],
    ["LOOK_AT", "$PLAYER_N", "$MY_GROUP_ID", 5, true]
  ]
  ```

---

### "MAP"

*Arguments*:
  1. `inputList` (list)
  2. `functionName` (string, all caps)

  Take the input list and returns an equal-sized list where the `ith` element is the result of function_name being called on element `i` of `inputList`. The function must take exactly 1 argument.

  *Returns*:
  (list) The result of the map operation.

  *Examples*:
  ```
  [
    ["VAR", "$MY_LIST", ["LIST", 1, 2, 3]],
    ["MAP", "$MY_LIST", "MULTIPLY_BY_TWO"]
  ]
  ```
  Assuming you have `MULTIPLY_BY_TWO` defined, this would return:
  ```
  [2, 4, 6]
  ```

---

### "MAP_DELETE"

*Arguments*:
  1. `object` (object)
  2. `key` (any)

  Deletes the entry in `object` for a specific `key`. If the `key` does not exist, returns `object` unchanged.

  *Returns*:
  (object) The updated object.

---

### "MAP_GET"

*Arguments*:
  1. `object` (object)
  2. `key` (any)
  3. `default` (any, optional)

  Gets the value for a specific `key` in `object`. If `key` is present in `object` then its value is returned. Otherwise, `default` is returned. If `default` is not provided, `null` is used.

  *Returns*:
  (any) The result.

---

### "MAP_HAS_KEY"

*Arguments*:
  1. `object` (object)
  2. `key` (any)

  Returns whether the given `key` exists in the given `object`.

  *Returns*:
  (boolean) The result.

---

### "MAP_KEYS_TO_LIST"

*Arguments*:
  1. `object` (object)

  Returns all keys from `object` as list.

  *Returns*:
  (list) List of keys.

---

### "MAP_PUT"

*Arguments*:
  1. `object` (object)
  2. `key` (any)
  3. `value` (any)

  Puts the given `value` under `key` in `object`.

  *Returns*:
  (object) The updated object.

---

### "MAP_SET"

*Arguments*:
  Any number of arguments

  In DragnLang, the 'MAP_SET' operation is used to create a set of values.

  If there is only one argument and it's a list, then the set is initialized with elements of that list (duplicate values will be discarded). If it's a set, then the set is initialized with elements of that set. If it's an object, then the set is initialized with keys of that object.

  *Returns*:
  (set) A set containing the results of evaluating each argument.

---

### "MAP_SET_DELETE"

*Arguments*:
  1. `set` (set)
  2. `value` (any)

  Deletes `value` from `set`. If the `value` does not exist, returns `set` unchanged.

  *Returns*:
  (set) The updated set.

---

### "MAP_SET_HAS"

*Arguments*:
  1. `set` (set)
  2. `value` (any)

  Returns whether the given `value` exists in the given `set`.

  *Returns*:
  (boolean) The result.

---

### "MAP_SET_PUT"

*Arguments*:
  1. `set` (set)
  2. `value` (any)

  Inserts `value` into `set` if `set` doesn't already contain it.

  *Returns*:
  (set) The updated set.

---

### "MAP_SET_TO_LIST"

*Arguments*:
  1. `set` (set)

  Returns all values from `set` as list.

  *Returns*:
  (list) List of values.

---

### "MAP_VALUES_TO_LIST"

*Arguments*:
  1. `object` (object)

  Returns all values from `object` as list.

  *Returns*:
  (list) List of values.

---

### "MAX"

*Arguments*:
  1. `list` (list of numbers)

  *Returns*:
  (number) The highest number in the list. Non-numbers are removed from the list.

  *Examples*:
  ```
  ["MAX", ["LIST", 5, 4, 6]] => 6
  ["MAX", ["LIST", 5, 4, 6, null]] => 6
  ["MAX", ["LIST", null, 5, -1, 6]] => 6
  ["MAX", ["LIST", null, null, null]] => error
  ```

---

### "MIN"

*Arguments*:
  1. `list` (list of numbers)

  *Returns*:
  (number) The lowest number in the list. Non-numbers are removed from the list.

  *Examples*:
  ```
  ["MIN", ["LIST", 5, 4, 6]] => 4
  ["MIN", ["LIST", 5, 4, 6, null]] => 4
  ["MIN", ["LIST", null, 5, -1, 6]] => -1
  ["MIN", ["LIST", null, null, null]] => error
  ```

---

### "MODULO"

*Arguments*:
  1. `dividend` (integer)
  2. `divisor` (integer)

  Computes the modulo remainder of an integer division of the `dividend` by the `divisor`. The result will always have the sign of the `divisor`.

  *Returns*:
  (integer) The result of the division.

---

### "MOVE_CARD"

*Arguments*:
  1. `cardId` (string)
  2. `destGroupId` (string)
  3. `destStackIndex` (number)
  4. `destCardIndex` (number, optional, defaults to 0)
  5. `options` (object, optional)

  Moves the card with the given `cardId` to a new stack inserted at position `destStackIndex` of `destGroupId`. A `stackIndex` of -1 will insert the new stack at the end of the group.

  If `destCardIndex` is provided, the card is inserted at that index within the stack. To attach the card to the back of a stack, set `destCardIndex` to -1. Not that if you are setting this to a value other than 0, you must also provide {"combine": true} in the `options` object, as you are combining this card with an existing stack.

  The `options` object can contain the following optional properties:
  - `combine` (boolean): `"left"|"right"|"top"|"bottom"|"behind"` The card will be combined with the stack at `destStackIndex` instead of inserting a new stack, in the direction specified.
  - `allowFlip` (boolean): If false, the card will ignore the `onCardEnter.currentSide` setting of whatever group it is moving to.

  *Returns*:
  (game state) The game state with the card moved.

  *Examples*:

  Move the active card to the top of its associated discard pile:
  ```
  ["MOVE_CARD", "$ACTIVE_CARD_ID", "$ACTIVE_CARD.discardGroupId", 0]
  ```
  Move the active card to the bottom of its associated deck:
  ```
  ["MOVE_CARD", "$ACTIVE_CARD_ID", "$ACTIVE_CARD.deckGroupId", -1]
  ```
  Move the active card to the rightmost place in your play area (assuming you have groups called "player1PlayArea", "player2PlayArea", etc.)
  ```
  ["MOVE_CARD", "$ACTIVE_CARD_ID", "{{$PLAYER_N}}PlayArea", -1]
  ```
  Attach the active card to the back of the stack at index 0 of the your play area:
  ```
  ["MOVE_CARD", "$ACTIVE_CARD_ID", "{{$PLAYER_N}}PlayArea", 0, -1, {"combine": true}]
  ```
  Move the top of your deck to your play area without flipping it:
  ```
  ["MOVE_CARD", "$GAME.groupById.{{$PLAYER_N}}Deck.parentCardIds.[0]", "{{$PLAYER_N}}PlayArea", -1, 0, {"allowFlip": false}]
  ```

---

### "MOVE_STACK"

*Arguments*:
  1. `stackId` (string)
  2. `destGroupId` (string)
  3. `destStackIndex` (number)
  4. `options` (object) (optional)

  Takes the stack with the given `stackId` and inserts it into the group with the given `destGroupId` at stack index `destStackIndex`.

  If `destStackIndex` is -1, the stack will be inserted at the end of the group.

  See `MOVE_CARD` for details on the `options` object.

  *Returns*:
  (game state) The game state with the stack moved.

  *Examples*:

  Move the stack associated with the active card, with all its attachments, to the end of a group called `sharedSetAside`:
  ```
  ["MOVE_STACK", "$ACTIVE_CARD.stackId", "sharedSetAside", -1]
  ```

  Move the stack associated with the active card to the beginning of a group called `player1Discard`:
  ```
  ["MOVE_STACK", "$ACTIVE_CARD.stackId", "player1Discard", 0]
  ```
  Note that is `player1Discard` has the `"canHaveAttachments": false` property set, the stack taken apart when and all cards will be given their own stack.

  Also note that moving an entire stack to a discard in this way might not result in the intended behavior if you have cards in that stack that should be assigned to different discard piles. You may want to loop through the stack instead and discard each card to its associated discard pile.

---

### "MOVE_STACKS"

*Arguments*:
  1. `origGroupId` (string)
  2. `destGroupId` (string)
  3. `topN` (number, optional, defaults to the length of the stack)
  4. `position` (string, optional, defaults to "shuffle")
  5. `options` (object, optional)

  Moves the top `topN` stacks from the group with the given `origGroupId` to the group with the given `destGroupId`.

  If `topN` is `-1` or is greater than the number of stacks in the origin group, all stacks will be moved.

  The `position` argument can be one of the following:
  - "shuffle": The stacks are shuffled into the destination group.
  - "top": The stacks are inserted at the top of the destination group.
  - "bottom": The stacks are inserted at the bottom of the destination group.

  If the `position` argument is not provided, the default is "shuffle". For a row of cards in play, "top" is the leftmost position and "bottom" is the rightmost position.

  The `options` object can contain the following properties:
  - `allowFlip` (boolean): If false, the cards will ignore the `onCardEnter.currentSide` setting of whatever group they are moving to.

  *Returns*:
  (game state) The game state with the stacks moved.

  *Examples*:

  Move the top 3 stacks from the group called `sharedSetAside` to the group called `player1Discard`:
  ```
  ["MOVE_STACKS", "sharedSetAside", "player1Discard", 3, "top"]
  ```
  Move all stacks from the group called `player1Discard` to bottom of the group called `player1Deck`:
  ```
  ["MOVE_STACKS", "player1Discard", "player1Deck", -1, "bottom"]
  ```
  Shuffle all stacks from the group called `player1Discard` into the group called `player1Deck`:
  ```
  ["MOVE_STACKS", "player1Discard", "player1Deck", -1]
  ```
  Move 10 stacks from the group called `player1Deck` to the rightmost of the group called `player1PlayArea` without flipping the cards:
  ```
  ["MOVE_STACKS", "player1Deck", "player1PlayArea", 10, "bottom", {"allowFlip": false}]
  ```

---

### "MULTIPLY"

*Arguments*:
  1. `lhs` (number)
  2. `rhs` (number)

  Multiplies the two numbers together. If either number is `null`, it is treated as `0`.

  *Returns*:
  (number) The result of the multiplication.

  *Examples*:

  Multiply 3 by 4:
  ```
  ["MULTIPLY", 3, 4]
  ```
  Multiply the value of the variable `X` by 5:
  ```
  ["MULTIPLY", "$X", 5]
  ```

---

### "MULTI_VAR"

*Arguments*:
  Any number of pairs of variable names and values

  Defines a the local variables with the given names and values. This variable can only be accessed within the current scope or lower/child scopes. The values are evaluated prior to assignment.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Define a variable `X` with the value 5 and `Y` with the value 10:
  ```
  ["VAR", "$X", 5, "$Y", 10]
  ```
  ```
  [
    ["VAR", "$X", 5],
    ["MULTI_VAR", "$X", 10, "$Y", "$X"] // This will define X as 10 and Y as 5
    ["LOG", "$X"], // Logs 10
    ["LOG", "$Y"] // Logs 5
  ]
  ```

---

### "MULTI_VAR_NO_EVAL"

*Arguments*:
  Any number of pairs of variable names and values

  Defines a the local variables with the given names and values. This variable can only be accessed within the current scope or lower/child scopes. The values are not evaluated prior to assignment.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Define a variable `X` with the value 5 and `Y` with the value 10:
  ```
  ["VAR", "$X", 5, "$Y", 10]
  ```
  ```
  [
    ["VAR", "$X", 5],
    ["MULTI_VAR_NO_EVAL", "$X", 10, "$Y", "$X"] // This will define X as 10 and Y as '$X'
    ["LOG", "$X"], // Logs 10
    ["LOG", "$Y"] // Logs '$X'
  ]
  ```

---

### "NEXT_PLAYER"

*Arguments*:
  1. `currentPlayerI` (string like "player1")

  Returns the next player in the game, based on the number of players in the game.


  *Returns*:
  (string like "player2") The id of the next player.

  *Examples*:

  In a 2-player game:
  ```
  ["NEXT_PLAYER", "player1"] -> "player2"
  ```
  In a 3-player game:
  ```
  ["NEXT_PLAYER", "player2"] -> "player3"
  ```
  In a 3-player game:
  ```
  ["NEXT_PLAYER", "player3"] -> "player1"
  ```
  In a 1-player game:
  ```
  ["NEXT_PLAYER", "player1"] -> "player1"
  ```

---

### "NEXT_STEP"

*Arguments*:
  None

  Advances `$GAME.stepId` by one step.

  *Returns*:
  (game state) The game state with the step advanced by one.

---

### "NOT"

*Arguments*:
  1. `value` (boolean)

  Returns the logical NOT of `value`.

  *Returns*:
  (boolean) The result of the NOT operation.

  *Examples*:

  Check if the value of the variable `X` is not true:
  ```
  ["NOT", "$X"]
  ```

---

### "NOT_EQUAL"

*Arguments*:
  1. `lhs` (any)
  2. `rhs` (any)

  Returns `true` if the two values are not equal, `false` otherwise.

  *Returns*:
  (boolean) The result of the comparison.

  *Examples*:

  Check if the value of the variable `X` is not equal to 5:
  ```
  ["NOT_EQUAL", "$X", 5]
  ```

---

### "OBJ_GET_BY_PATH"

*Arguments*:
  1. `object` (object)
  2. `keyList` (list of keys, like `["LIST", "tokens", "damage"]`)

  Returns the value at the given `keyList` path in the object. If the path is invalid, returns `null`.

  This function is not normally used due to the convenience of the dot syntax for accessing object properties.

  *Returns*:
  (any) The value at the given path in the object.

  *Examples*:

  Check if the number of damage tokens on the active card equals or exceeds its hitPoints
  ```
  ["GREATER_EQUAL",
    ["OBJ_GET_BY_PATH",  "$ACTIVE_CARD", ["LIST", "tokens", "damage"]],
    ["OBJ_GET_BY_PATH",  "$ACTIVE_CARD", ["LIST", "hitPoints"]]
  ]
  ```
  This is equivalent to the dot syntax:
  ```
  ["GREATER_EQUAL",
    "$ACTIVE_CARD.tokens.damage",
    "$ACTIVE_CARD.hitPoints"
  ]
  ```

---

### "OBJ_GET_VAL"

*Arguments*:
  1. `object` (object)
  2. `key` (string)

  Returns the value of the given `key` in the given `object`.

  This is normally not used due to the convenience of the dot syntax for accessing object properties.

  *Returns*:
  (any) The value of the given key in the object.

  *Examples*:

  If the active card has a rotation on 90, set it to 0:
  ```
  ["COND",
    ["EQUAL", ["OBJ_GET_VAL", "$ACTIVE_CARD", "rotation"], 90],
    [
      ["LOG", "{{$ALIAS_N}} rotated {{$ACTIVE_FACE.name}} back to 0"]
      ["SET", "/cardById/$ACTIVE_CARD_ID/rotation", 0]
    ]
  ]
  ```
  This is equivalent to the dot syntax:
  ```
  ["COND",
    ["EQUAL", "$ACTIVE_CARD.rotation", 90],
    [
      ["LOG", "{{$ALIAS_N}} rotated {{$ACTIVE_FACE.name}} back to 0"]
      ["SET", "/cardById/$ACTIVE_CARD_ID/rotation", 0]
    ]
  ]
  ```

---

### "OBJ_SET_VAL"

*Arguments*:
  1. `object` (object)
  2. `key` (string)
  3. `value` (any)

  Sets the value of the given `key` in the given `object` to `value`.

  This function is not often used, because setting an object's value in this way will not update that object in the game state. It is only useful for updating the value of a temporary object.

  *Returns*:
  (object) The object with the value set.

  *Examples*:

  The following will ***not*** have the intended effect. It will return the active card object with the rotation modified. It will not return an updated game state with the card's rotation modified.
  ```
  ["OBJ_SET_VAL", "$ACTIVE_CARD", "rotation", 90]
  ```
  To update a card's property and return the new game state you must use the `SET`, `INCREASE_VAL`, or `DECREASE_VAL` operations:
  ```
  ["SET", "/cardById/$ACTIVE_CARD_ID/rotation", 90]
  ```

---

### "ONE_CARD"

*Arguments*:
  1. `variableName` (string)
  2. `condition` (DragnLang code)

  Searches through the cards in an arbitrary order and returns the first card it finds that matches the condition. As it loops through the cards, it will assign each card to the variable name given in the first argument. This variable can then be used to reference the card in the condition.

  If no card is found that matches the condition, this function will return `null`.

  *Returns*:
  (object) The first card that matches the condition.

  *Examples*:

  Find a card in the game that has the `"suit": "spades"` and `"value": "Queen"` properties on its side A face:
  ```
  ["ONE_CARD",
    "$CARD",
    ["AND",
      ["EQUAL", "$CARD.sides.A.suit", "spades"],
      ["EQUAL", "$CARD.sides.A.value", "Queen"]
    ]
  ]
  ```

  Find a card in the game that has the `"suit": "spades"` and `"value": "Queen"` face properties, and log whether it is in play or not.
  ```
  [
    ["VAR", "$MATCHED_CARD", ["ONE_CARD",
      "$CARD",
      ["AND",
        ["EQUAL", "$CARD.sides.A.suit", "spades"],
        ["EQUAL", "$CARD.sides.A.value", "Queen"]
      ]
    ]],
    ["COND",
      ["AND",
        ["NOT_EQUAL", "$MATCHED_CARD", null],
        ["EQUAL", "$MATCHED_CARD.inPlay", true]
      ],
      ["LOG", "Found card with suit spades and value Queen in play."],
      ["TRUE"],
      ["LOG", "Did not find card with suit spades and value Queen in play."]
    ]
  ]
  ```

---

### "ONE_CARD_WITH_FACE_KEY_VAL"

*Arguments*:
  1. `key` (string)
  2. `val` (any)
  3. `side` (string, optional, default: "A")

  Searches through the cards in an arbitrary order and returns the first card it finds where the card's ["sides"][side][key] == val. This is more heavily optimized compared to the `ONE_CARD` function.

  If no card is found that matches the condition, this function will return `null`.

  *Returns*:
  (object) The first card that matches the name.

  *Examples*:

  Find a card in the game that has the name "Queen" on its "A" side:
  ```
  ["ONE_CARD_WITH_FACE_KEY_VAL", "name", "Queen"]
  ```

---

### "OR"

*Arguments*:
  Any number of boolean values

  Returns true if any of the values are true, false otherwise.

  *Returns*:
  (boolean) The result of the OR operation.

  *Examples*:

  Check if the value of the variable `X` is true or the value of the variable `Y` is true:
  ```
  ["OR", "$X", "$Y"]
  ```
  Check if the value of the variable `X` is true or the value of the variable `Y` is true or the value of the variable `Z` is true:
  ```
  ["OR", "$X", "$Y", "$Z"]
  ```

---

### "PLURAL_INDEX"

*Arguments*:
  1. `input` (anything)
  2. `languageString` (string, optional)

  Returns i18n "plural index" for the abs of integer representation of `input` in a supported language. For integer representation see `INSPECT_INT`. For supported languages, see `LANGUAGE`.

  For example, in English, index of 0 is returned for a value of 1, while for all other values index of 1 is returned. Different languages have different rules (and up to 6 indices).

  Returned index can be used to select correct form of text to be logged or shown (via labels incorporating that index in their id or language key) for any given integer value in any supported language. See `FORMAT`.

  Rules taken from: https://www.gnu.org/savannah-checkouts/gnu/gettext/manual/html_node/Plural-forms.html

  *Returns*:
  (integer) The result of the operation.

---

### "POINTER"

*Arguments*:
  1. `code` (DragnLang code)

  Creates a pointer to a `code` and does not evaluate `code` right away. Useful for creating lambdas or other functions that need to be evaluated later.

  To call the code that was passed in, use the `"ACTION_LIST"` function to evaluate the code and get the result.

  *Returns*:
  (DragnLang code) The code that was passed in.

  *Examples*:

  ```
  [
    ["VAR", "$LAZY_ADD", ["POINTER", ["ADD", "$A", "$B"]]],
    ["VAR", "$A", 5],
    ["VAR", "$B", 3],
    ["VAR", "$RESULT", ["ACTION_LIST", "$LAZY_ADD"]],
    ["LOG", "$RESULT"], // Logs 8
    ["VAR", "$B", 20],
    ["VAR", "$RESULT", ["ACTION_LIST", "$LAZY_ADD"]],
    ["LOG", "$RESULT"], // Logs 25
  ]
  ```

---

### "PREV"

*Arguments*:
  None

  Returns the game state before the current game state. This function can only be used in `gameDef.automation`, and is used to see whether a value being `SET` has changed.

  *Returns*:
  (object) The game state before the current game state.

  *Examples*:

  In `gameDef.automation`:
  ```
  {
    "_comment": "Recompute the threat in the staging area when a card is flipped",
    "type": "trigger",
    "listenTo": ["/cardById/*/currentSide"],
    "condition": ["AND",
                    ["EQUAL", "$TARGET.groupId", "sharedStagingArea"],
                    ["NOT_EQUAL", "$TARGET.currentSide", ["PREV", "$TARGET.currentSide"]]
                ],
    "then": ["COMPUTE_STAGING_THREAT"]
  }
  ```

---

### "PREV_STEP"

*Arguments*:
  None

  Moves `$GAME.stepId` backward one step.

  *Returns*:
  (game state) The game state with the step advanced backward by one.

---

### "PROCESS_MAP"

*Arguments*:
  1. `object` (object)

  Normally, when DragnLang evaluates an object, it returns that raw object. This function will return an object where each value has been processed as if it were DragnLang code.

  *Returns*:
  (object) The processed object.

  *Examples*:

  ```
  [
    ["VAR", "$B", 2],
    ["VAR", "$OBJ1", {"a": 1, "b": "$B"}],
    ["LOG", "$OBJ1"], // {"a": 1, "b": "$B"}
    ["LOG", ["PROCESS_MAP", "$OBJ1"]] // {"a": 1, "b": 2}
  ]
  ```

---

### "PROMPT"

*Arguments*:
  1. `targetPlayerI` (string like "player1") or `targetPlayerList` (list of such strings)
  2. `promptId` (string)

  Prompts the given player(s) with the prompt corresponding to `promptId`, as defined in `gameDef.prompts`.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Assuming that in `gameDef.prompts` you have a prompt with the id `chooseTargetPlayer` that prompts the player to choose a target player, you can show this prompt to player1:
  ```
  ["PROMPT", "player1", "chooseTargetPlayer"]
  ```
  Show a prompt to player1 and player2 to choose a target player:
  ```
  ["PROMPT", ["LIST", "player1", "player2"], "chooseTargetPlayer"]
  ```
  Show a prompt to all players to choose a target player (using the built-in `$PLAYER_ORDER` variable to get the list of players in order of their turn):
  ```
  ["PROMPT", "$PLAYER_ORDER", "chooseTargetPlayer"]
  ```

  The `message` field and option `label` fields in the prompt definition support the same rich text tokens as LOG (inline images, card hover links, hyperlinks). See the LOG documentation for the full token reference.

---

### "PROMPT_ADD_OPTION"

*Arguments*:
  1. `targetPlayerI` (string like "player1") or `targetPlayerList` (list of such strings)
  2. `label` (string)
  3. `hotkey` (string)
  4. `promptCode` (DragnLang code, optional)

  Adds an option to the most recent prompt for the given player(s).

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Assuming player1 currently has a prompt to let them press `1` to "Deal 1 damage to player 2", and you want to add an option to allow them to press `5` to deal 5 damage instead:
  ```
  ["PROMPT_ADD_OPTION",
    "player1",
    "Deal 5 damage to player 2",
    "5",
    [
      ["LOG", ["GET_ALIAS", "player1"], " dealt 5 damage to ", ["GET_ALIAS", "player2"]],
      ["DECREASE_VAL", "/playerData/player2/health", 5]
    ]
  ]
  ```

---

### "RANDOM_INT"

*Arguments*:
  1. `min` (integer)
  2. `max` (integer)

  Returns a random integer between `min` and `max`, inclusive.

  *Returns*:
  (integer) The random integer.

---

### "REGEX_REPLACE"

*Arguments*:
  1. `inputString` (string)
  2. `regexString` (string)
  3. `replacementString` (string)

  Replaces each occurrence of the regex in the input string with the given value.

  *Returns*:
  (string) The updated string.

---

### "REMOVE_ALL_TEMP_TOKENS"

*Arguments*:
  1. `timing` ('step'|'phase'|'round')

  Removes all temporary tokens from a card that were added during the given `timing` phase.

  *Returns*:
  (game state) The game state with all temporary tokens removed for the given `timing`.

  *Examples*:

  ```
  ["REMOVE_ALL_TEMP_TOKENS", "phase"]
  ```

---

### "REMOVE_FIRST_FROM_LIST_BY_VALUE"

*Arguments*:
  1. `list` (list)
  2. `value` (any)

  Removes first occurrence of `value` from `list`.

  *Returns*:
  (list) The updated list.

---

### "REMOVE_FROM_LIST_BY_VALUE"

*Arguments*:
  1. `list` (list)
  2. `value` (any)

  Removes all occurrences of `value` from `list`.

  *Returns*:
  (list) The updated list.

---

### "REPLACE_STRING_IN_LIST"

*Arguments*:
  1. `inputList` (list)
  2. `stringToReplace` (string)
  3. `replacementString` (string)

  Replaces each occurrence of the `stringToReplace` in the input list (even substrings) with the given `replacementString`. Works on deeply nested lists.

  *Returns*:
  (string) The updated list.

---

### "REQUEST_HTML"

*Arguments*:
  1. `url` (string)

  Makes an HTTP GET request to the given URL and returns the HTML response as a string.
  Includes browser-like User-Agent header to avoid being blocked by some sites.

  *Returns*:
  (string) The HTML content from the URL.

  *Example*:
  ```
  ["REQUEST_HTML", "https://example.com/page"]
  ```

---

### "REQUEST_JSON"

*Arguments*:
  1. `url` (string)

  Makes an HTTP GET request to the given URL and parses the JSON response.

  *Returns*:
  (map/list) The parsed JSON data from the URL.

  *Example*:
  ```
  ["REQUEST_JSON", "https://api.example.com/data"]
  ```

---

### "REQUEST_POST"

*Arguments*:
  1. `url` (string) - The endpoint URL
  2. `body` (map) - The request body (will be JSON encoded)
  3. `headers` (map, optional) - Custom headers as key-value pairs

  Makes an HTTP POST request with a JSON body and optional custom headers.
  Returns the parsed JSON response.

  *Returns*:
  (map/list) The parsed JSON response data.

  *Example without custom headers*:
  ```
  ["REQUEST_POST",
    "https://api.example.com/endpoint",
    ["OBJ", "key1", "value1", "key2", "value2"]
  ]
  ```

  *Example with custom headers (like authorization)*:
  ```
  ["REQUEST_POST",
    "https://gapi.rangersdb.com/v1/graphql",
    ["OBJ",
      "operationName", "getCampaign",
      "variables", ["OBJ", "campaignId", 6642],
      "query", "query getCampaign($campaignId: Int!) { ... }"
    ],
    ["OBJ",
      "authorization", "Bearer YOUR_TOKEN_HERE"
    ]
  ]
  ```

---

### "RESET_GAME"

*Arguments*:
  None

  Resets the current game to its initial state by creating a new game with the same
  room slug, user, plugin, and options as the current game.

  *Returns*:
  (game state) A fresh game state with all cards removed and all state reset.

  *Examples*:

  Reset the current game:
  ```
  ["RESET_GAME"]
  ```

---

### "RESET_INDEX"

*Arguments*:
  None

  Calls "SET" on the current stackIndex and cardIndex of each card in the game, triggering any automations that listen to those values.

  The built-in move functions like `MOVE_CARD` and `MOVE_STACK` update the `stackIndex` and `cardIndex` of cards automatically, but don't use `SET` while doing so, so automations that are listening to those values won't trigger. This function can be used after a card moves to trigger those automations manually.

  *Returns*:
  (game state) The game state.

---

### "REVERSE_LIST"

*Arguments*:
  1. `list` (list)

  Reverses a list.

  *Returns*:
  (list) The reversed list.

  *Examples*:

  ```
  ["REVERSE_LIST", ["LIST", "player1", "player2", "player3", "player4"]]
  ```
  Or
  ```
  ["REVERSE_LIST", "$PLAYER_ORDER"]
  ```

---

### "ROUND_TO_INT"

*Arguments*:
  1. `val` (string or float)

  Converts a `val` to nearest integer.

  *Returns*:
  (int) The integer value closest to `val`.

  *Examples*:

  ```
  ["ROUND_TO_INT", "4.9"] # returns 5
  ```
  Or
  ```
  ["ROUND_TO_INT", 5.5] # returns 6
  ```

---

### "SAVE_GAME"

*Arguments*:
  None

  Saves the current game state to the database for the current player.
  The game is saved as a replay that can be loaded later.

  *Returns*:
  (game state) The unchanged game state.

  *Examples*:

  Save the current game:
  ```
  ["SAVE_GAME"]
  ```

---

### "SELECT_CARDS"

Updates the multiSelect GUI state for specific players by setting which cards are selected.
  This enables multi-selection functionality in the client interface and automatically
  enables the multiSelect mode.

  *Arguments*:
  1. `targetPlayerI` (string like "player1") or `targetPlayerList` (list of such strings)
  2. `selectedCards` (list of card IDs)

  The specified cards will become selected in the target player(s)'s GUI, enabling
  multi-selection mode and highlighting the selected cards.

  *Examples*:

  ```elixir
  # Select specific cards for player1
  ["SELECT_CARDS", "player1", ["LIST", "a27c4ed1-2cb5-43af-b49f-2a9fc7f202cf"]]

  # Select cards for multiple players
  ["SELECT_CARDS", ["player1", "player2"], ["LIST", "a27c4ed1-2cb5-43af-b49f-2a9fc7f202cf"]]

  # Select cards for all players
  ["SELECT_CARDS", $PLAYER_ORDER, ["LIST", "a27c4ed1-2cb5-43af-b49f-2a9fc7f202cf"]]

  # Clear selection for a player by passing empty array
  ["SELECT_CARDS", "player1", []]

  # Select all cards in a player's hand
  ["SELECT_CARDS", "player1", "$GAME.groupById.player1Hand.parentCardIds"]

  # Select cards dynamically based on game state
  ["SELECT_CARDS", "$PLAYER_N", ["SOME_CUSTOM_FUNCTION_THAT_RETURNS_A_LIST_OF_CARD_IDS"]]
  ```

  *GUI Effect*:
  - Sets `playerUi.multiSelect.enabled = true`
  - Sets `playerUi.multiSelect.cardIds = selectedCards`
  - Only affects the specified target players
  - Cards become visually selected in the client interface
  - This only affects the GUI, not the game state, so if a user refreshes their webpage the selection will be lost.

  *Returns*:
  (game state) The updated game state with pending GUI updates.

---

### "SET"

*Arguments*:
  1. `path` (string of keys separated by `/`)
  2. `value` (any)

  Sets the value at the given path in the game state. Triggers an automation that is listening to `path`.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Set the value of `player1`'s `hitPoints` to 20:
  ```
  ["SET", "/playerData/player1/hitPoints", 20]
  ```
  Set the number of damage tokens on the active card to 0:
  ```
  ["SET", "/cardById/$ACTIVE_CARD_ID/tokens/damage", 0]
  ```
  Make a facedown active card visible to the player that triggered the action list:
  ```
  ["SET", "/cardById/$ACTIVE_CARD_ID/peeking/$PLAYER_N", true]
  ```

---

### "SET_LAYOUT"

*Arguments*:
  1. `playerI` (string like "player1")
  2. `layoutId` (string matching a layout id in `gameDef.layouts`)

  Sets the layout of the given player to the layout with the given id. If `playerI` is "shared", the layout for all players and spectators is updated.

  The shared layout (visible to spectators) is found at `/layout` and the player-specific layout is found at `/playerData/playerI/layout`.

  The shared layout id is found at `/layoutId` and the player-specific layout id is found at `/playerData/playerI/layoutId`.

  *Returns*:
  (game state) The updated game state.

---

### "SHOW_MODAL"

*Arguments*:
  1. `targetPlayerI` (string like "player1") or `targetPlayerList` (list of such strings)
  2. `modalId` (string) - which dialog to open; one of:
     - `"prebuilt_deck"`: load a prebuilt deck (gameDef.preBuiltDecks)
     - `"public_deck"`: load a public deck
     - `"custom_decks"`: the custom deck builder
     - `"custom_content"`: custom cards
     - `"card"`: spawn a card
     - `"settings"`: preferences

  Opens a dialog on the target player(s)' screens, as if they had picked it from
  the menu. It only opens on screens where that seat is taken; it has no effect
  on the game state and is not replayed by undo or redo.

  *Returns*:
  (game state) The game state, unchanged apart from the pending GUI update.

  *Examples*:

  After the number of players is chosen, have player1 pick a quest:
  ```
  ["SHOW_MODAL", "player1", "prebuilt_deck"]
  ```

  Have every player load a deck:
  ```
  ["SHOW_MODAL", "$PLAYER_ORDER", "prebuilt_deck"]
  ```

---

### "SHUFFLE_BOTTOM_X"

*Arguments*:
  1. `groupId` (string)
  2. `x` (integer)

  Shuffles the bottom `x` cards of the group with the given ID.

  *Returns*:
  (game state) The updated game state.

---

### "SHUFFLE_GROUP"

*Arguments*:
  1. `groupId` (string)

  Shuffles the cards in the group with the given ID.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Shuffle the cards in the group with the ID `player1Deck`:
  ```
  ["SHUFFLE_GROUP", "player1Deck"]
  ```

---

### "SHUFFLE_LIST"

*Arguments*:
  1. `list` (list)

  Shuffles the given list.

  *Returns*:
  (list) The shuffled list.

  *Examples*:

  Get a random list of players
  ```
  ["SHUFFLE_LIST", ["LIST", "player1", "player2", "player3", "player4"]]
  ```
  Or
  ```
  ["SHUFFLE_LIST", "$PLAYER_ORDER"]
  ```

---

### "SHUFFLE_TOP_X"

*Arguments*:
  1. `groupId` (string)
  2. `x` (integer)

  Shuffles the top `x` cards of the group with the given ID.

  *Returns*:
  (game state) The updated game state.

---

### "SORT_OBJ_LIST"

*Arguments*:
  1. `listOfObjects` (list)
  2. `variableName` (string)
  3. `lambdaFunction` (DragnLang code)

  Sorts the given list or objects by the given key in ascending order. To sort in descending order, combine with the `REVERSE_LIST` function.

  As it loops through the objects, it will assign each object to the variable name given in the second argument. This variable can then be used in the lambda function to reference the object.

  The return value of the lambda function should be a value that can be compared with the `<` operator. For example, if you are sorting a list of objects by their `name` property, the lambda function should return the value of the `name` property.

  *Returns*:
  (list) The sorted list of objects.

  *Examples*:

  Sort the cards in player1Deck by their side A `name` property:
  ```
  ["SORT_OBJ_LIST", "$GAME.groupById.player1Deck.parentCards", "$CARD", "$CARD.sides.A.name"]
  ```
  Sort the cards in player1Deck such that all Event type cards are at the end. We have the lambda function return 1 if the card is an Event, and 0 otherwise:
  ```
  ["SORT_OBJ_LIST",
    "$GAME.groupById.player1Deck.parentCards",
    "$CARD",
    ["COND",
      ["EQUAL", "$CARD.sides.A.type", "Event"],
      1,
      ["TRUE"],
      0
    ]
  ]
  ```

---

### "SPLIT_STRING"

*Arguments*:
  1. `inputString` (string)
  2. `separatorString` (string)

  Divides the given inputString into a list of parts using separatorString as a separator. Empty strings are removed from the result.

  *Returns*:
  (list) The result of the operation.

---

### "STOP_LOOKING"

*Arguments*:
  1. `playerI` (string like "player1")
  2. `option` (string, optional, defaults to "hide")

  Closes the browse window for the given player. By default it sets that player's visibility of all cards in the group to false, but
  if `option` is `keepPeeking`, it keeps the visibility of the cards as it was when the browse window was opened.

  To shuffle the cards in the group after closing the browse window, see `SHUFFLE_GROUP`.

  *Returns*:
  (game state) The game state with the browse window closed.

---

### "STRING_TO_OBJ"

*Arguments*:
  1. `json_string` (string)

  Parses a JSON string and returns the corresponding Elixir data structure (map or list).

  *Returns*:
  (map/list) The parsed JSON data.

  *Example*:
  ```
  ["STRING_TO_OBJ", "{\"name\": \"John\", \"age\": 30}"]
  ```

---

### "SUBSTRING"

*Arguments*:
  1. `string` (string)
  2. `start` (integer)
  3. `length` (integer)

  Returns a substring of the given string, starting at the given index and with the given length.

  *Returns*:
  (string) The substring.

---

### "SUBTRACT"

*Arguments*:
  1. `lhs` (number)
  2. `rhs` (number)

  Subtracts the second number from the first. If either number is null, it is treated as 0.

  *Returns*:
  (number) The result of the subtraction.

---

### "TARGET"

*Arguments*:
  1. `cardId` (string)

  Shorthand for `["SET", "/cardById/cardId/targeting/$PLAYER_N", true]`

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Target the active card:
  ```
  ["TARGET", "$ACTIVE_CARD_ID"]
  ```

---

### "TARGET_PLAYER_I"

*Arguments*:
  1. `cardId` (string)
  2. `playerI` (string)
  3. `value` (boolean, optional)

  Sets `playerI`'s targeting of `cardId` to `value` (default `true`).

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Set `player3`'s targeting of the active card:
  ```
  ["TARGET_PLAYER_N", "$ACTIVE_CARD_ID", "player3"]
  ```

---

### "TIME_IT"

*Arguments*:
  1. `label` (string)
  2. `code` (array)

  Executes the `code` and logs the time taken to execute it with the given `label`.
  *Returns*:
  (game state) The game state after executing the `code`.

  *Examples*:

  ```
  ["TIME_IT", "Drawing a card", ["DRAW_CARD"]]
  ```
  This will log the time taken to draw a card with the label "Drawing a card".

---

### "TO_INT"

*Arguments*:
  1. `val` (string or float)

  Converts a `val` to an integer.

  *Returns*:
  (int) The integer value of `val`.

  *Examples*:

  ```
  ["TO_INT", "5"]
  ```
  Or
  ```
  ["TO_INT", 5.5]
  ```

---

### "TO_LOWERCASE"

*Arguments*:
  1. `inputString` (string)

  Converts all characters in the given inputString to lowercase.

  *Returns*:
  (string) The result of the operation.

---

### "TO_UPPERCASE"

*Arguments*:
  1. `inputString` (string)

  Converts all characters in the given inputString to uppercase.

  *Returns*:
  (string) The result of the operation.

---

### "TRUE"

*Arguments*:
  None

  *Returns*:
  `true`

  *Examples*:

  ```
  ["COND",
    ["FALSE"],
    ["LOG", "This will not get logged"],
    ["TRUE"]
    ["LOG", "This will get logged"]
  ]
  ```

---

### "TYPE_OF"

*Arguments*:
  1. `input` (anything)

  Returns the type of `input`.

  *Returns*:
  (string) Type of `input` as string, one of: `null`, `boolean`, `integer`, `float`, `cardId`, `groupId`, `playerId`, `string`, `list`, `set`, `face`, `card`, `group`, `player`, `game`, `object`, `unknown`.

---

### "UNLOAD_CARDS"

*Arguments*:
  1. `playerI` (string like "shared" or "player1")

  Unloads the cards from the given player's deck. If `playerI` is "shared", it unloads the shared cards.

  *Returns*:
  (game state) The game with the cards unloaded.
  *Examples*:

---

### "UNSET"

*Arguments*:
  1. `path` (string of keys separated by `/`)

  Removes the key and is associated value at the given path in the game state. Does not trigger any automations.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  ```
  [
    ["SET", "/playerData/player1/hitPoints", 20],
    ["LOG", ["EQUAL", "$GAME.playerData.player1.hitPoints", 20]], // true
    ["UNSET", "/playerData/player1/hitPoints"],
    ["LOG", ["EQUAL", "$GAME.playerData.player1.hitPoints", null]] // true
  ]
  ```

---

### "UPDATE_LAYOUT"

*Arguments*:
  1. `path` (string of keys separated by `/`)
  2. `value` (any)

  Updates the shared layout and each player's layout at the given path to the given value.

  For example, if `path` is `"/layout/regions/sharedMainDeck/groupId"` and the value is `"sharedDeck2"`, it will update the shared layout at `"/layout/regions/sharedMainDeck/groupId"` to `"sharedDeck2"` and each player's layout at `"/playerData/playerI/layout/regions/sharedMainDeck/groupId"` to `"sharedDeck2"`.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  ```
  ["UPDATE_LAYOUT", "/layout/regions/sharedMainDeck/groupId", "sharedDeck2"]
  ```

---

### "UPDATE_VAR"

*Arguments*:
  1. `varName` (string beginning with `$`)
  2. `value` (any)

  Updates the value of the variable with the given name.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Update the value of the variable `X` to 5:
  ```
  [
    ["VAR", "$X", 5],
    ["LOG", "$X"], // 5
    ["UPDATE_VAR", "$X", 10],
    ["LOG", "$X"] // 10
  ]
  ```
  You also overwrite the variable with a new `VAR` operation. This works when at the same or lower/child scope, but if you want to update a variable in a higher/parent scope, you need to use `UPDATE_VAR`.
  ```
  [
    ["VAR", "$X", 5],
    ["LOG", "$X"], // 5
    [
      ["VAR", "$X", 10],
      ["LOG", "$X"] // 10
    ]],
    ["LOG", "$X"], // 5
    [
      ["UPDATE_VAR", "$X", 10],
      ["LOG", "$X"] // 10
    ],
    ["LOG", "$X"] // 10
  ]
  ```

---

### "VAR"

*Arguments*:
  1. `varName` (string beginning with `$`)
  2. `value` (any)

  Defines a local variable with the given name and value. This variable can only be accessed within the current scope or lower/child scopes.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Define a variable `X` with the value 5:
  ```
  ["VAR", "$X", 5]
  ```
  Scoping:
  ```
  [
    ["VAR", "$X", 5],
    [
      ["VAR", "$Y", 10],
      ["LOG", "$X"], // 5
      ["LOG", "$Y"] // 10
    ],
    ["LOG", "$X"], // 5
    ["LOG", "$Y"] // Error: Y is not defined
  ]
  ```

---

### "WHILE"

*Arguments*:
  1. `condition` (DragnLang code)
  2. `code` (DragnLang code)

  Executes `code` while `condition` is `true`.

  *Returns*:
  (game state) The updated game state.

  *Examples*:

  Simple counter:
  ```
  [
    ["VAR", "$X", 0],
    ["WHILE",
      ["LESS_THAN", "$X", 5],
      [
        ["LOG", "$X"],
        ["UPDATE_VAR", "$X", ["ADD", "$X", 1]]
      ]
    ]
  ]
  ```

  Define a function "DISCARD_UNTIL", which discards cards from a group until a specific kind of card is on top:
  ```
  [
    ["FUNCTION", "DISCARD_UNTIL", "$GROUP_ID", "$COND", [
      ["VAR", "$CARD_ID", "$GAME.groupById.$GROUP_ID.parentCardIds.[0]"],
      ["VAR", "$CARD", "$GAME.cardById.$CARD_ID"],
      ["WHILE",
        ["AND",
          ["NOT", ["ACTION_LIST", "$COND"]],
          ["GREATER_THAN", ["LENGTH", "$GAME.groupById.$GROUP_ID.stackIds"], 1]
        ],
        [
          ["MOVE_CARD", "$CARD_ID", "$CARD.discardGroupId", 0],
          ["UPDATE_VAR", "$CARD_ID", "$GAME.groupById.$GROUP_ID.parentCardIds.[0]"],
          ["UPDATE_VAR", "$CARD", "$GAME.cardById.$CARD_ID"]
        ]
      ]
    ]]
  ]
  ```
  This function can be used by defining a `$COND` as a pointer to some code:
  ```
    ["VAR", "$COND",
      ["POINTER",
        ["EQUAL", "$CARD.sides.A.type", "Enemy"]
      ]
    ]
  ```
  Then called like this:
  ```
  ["DISCARD_UNTIL", "sharedEncounterDeck", "$COND"]
  ```

---