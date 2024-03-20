# Built-in Variables

# ABILITY

*Arguments*:
1. card_id
2. side

Gets the card's databaseId and calls the ability actionList as defined in gameDef.automation.cards.<databaseId>.ability.<side>
*Returns*:
(any) The result of the ability actionList.


# ABORT

*Arguments*:
Any number of string arguments

Aborts all game state changes performed during the current backend process and halts the further eecution of the current actionList.

*Returns*:
(game state) The game state as it was prior to the most recent backend process, with sting arguments concatenated as an error message.


# ACTION_LIST

*Arguments*:
1. actionListId (string) or actionList (list)

If provided a string, gets the actionList from gameDef.actionLists. Then evaluates the actionList.

*Returns*:
(any) The result of the actionList.


# ADD

*Arguments*:
1. lhs (number)
2. rhs (number)

Adds the two numbers together. If either number is null, it is treated as 0.

*Returns*:
(number) The result of the addition.


# AND

*Arguments*:
Any number of boolean arguments

*Returns*:
(boolean) The result of the 'AND' operation.


# APPEND

*Arguments*:
1. list1 (list)
2. list2 (list)

Appends list2 to list1. If the first list is null, it is treated as an empty list.

*Returns*:
(list) The result of the append operation.


# ATTACH_CARD

*Arguments*:
1. card_id (string)
2. dest_card_id (string)

Attaches the card with card_id to the card with dest_card_id.

*Returns*:
(game state) The game state with the card attached.


# AT_INDEX

*Arguments*:
1. list (list)
2. index (number)

Returns the element at the given index in the list. If the list is null, it returns null.

*Returns*:
(any) The element at the given index in the list.


# CALC

*Arguments*:
1. string (string)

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




# COND

*Arguments*:
Any number of pairs of booleans and actionLists

*Returns*:
(any) The result of the actionList after the first true boolean. If no boolean is true, returns the game state.

*Example*:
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


# DECREASE_VAL

*Arguments*:
1. path (string)
2. delta (number)

Decreases the value at the given path by the given delta. If the current value at the given path is null, it is treated as 0.

*Returns*:
(game state) The game state with the value at the given path decreased by the given delta.


# DECREASE_VAR

*Arguments*:
1. var_name (string starting with $)
2. delta (number)

Decreases the value of the variable with the given name by the given delta. If the current value of the variable is null, it is treated as 0.

*Returns*:
(game state) The game state with the value of the variable with the given name decreased by the given delta.


# DEFINE

*Arguments*:
1. var_name (string starting with $)
2. value (any)

Defines a global variable with the given name and value. If the variable already exists, it is overwritten. The variable persists across scopes and erased at the end of the backend process.

*Returns*:
(game state) The game state with the variable with the given name defined with the given value.


# DEFINED

*Arguments*:
1. var_name (string starting with $)

Returns true if the variable with the given name is defined, false otherwise. If the variable's value is null it is considered undefined.

*Returns*:
(boolean) true if the variable with the given name is defined, false otherwise.


# DELETE_CARD

*Arguments*:
1. card_id (string)

Deletes the card with card_id from the game state. If the card is the only card in its stack, the stack is also deleted.

*Returns*:
(game state) The game state with the card deleted.


# DIVIDE

*Arguments*:
1. dividend (number)
2. divisor (number)

Divides the dividend by the divisor. If either number is null, it is treated as 0. If the divisor is 0, the result is null.

*Returns*:
(number | null) The result of the division.


# DRAW_CARD

*Arguments*:
1. num (number)
2. playerI (string) (optional)

Draws num cards from the playerI's deck to their hand. If playerI is not provided, it defaults to the current player. This function requires that you have groups named playerIDeck and playerIHand for I = 1, 2, ... gameDef.maxplayers.

*Returns*:
(game state) The game state with the cards drawn.


# EQUAL

*Arguments*:
1. lhs (any)
2. rhs (any)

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


# ERROR

*Arguments*:
1. message (string)

Adds an error message to the log.

*Returns*:
(game state) The game state with the error message added to the log.


# FACEUP_NAME_FROM_CARD_ID

*Arguments*:
1. card_id (string)

Gets the name of the faceup side of the card with card_id.

*Returns*:
(string) The name of the faceup side of the card with card_id.

*Example*
```
["LOG", "$ALIAS_N", " added 1 damage token to ", ["FACEUP_NAME_FROM_CARD_ID", "$ACTIVE_CARD_ID"]]
```


# FACEUP_NAME_FROM_STACK_ID

*Arguments*:
1. stack_id (string)

Gets the name of the faceup side of the card on the top of the stack with stack_id.

*Returns*:
(string) The name of the faceup side of the card on the top of the stack with stack_id.


# FALSE

*Arguments*:
None

*Returns*:
`false`


# FILTER_CARDS

*Arguments*:
1. var_name (string starting with $)
2. condition (actionList)

Filters the cards in the game by the given condition. var_name is the name of the variable that will be assigned to each card when the condition is evaluated.

*Returns*:
(list) The cards in the game that match the condition.

*Example*:
```
[
  ["VAR", "$SELECTED_CARDS",
    ["FILTER_CARDS",
      "$CARD",
      ["AND",
        ["EQUAL", ["VAR", "$CARD.type"], "Hero"],
        ["EQUAL", ["VAR", "$CARD.controller"], "player1"]
      ]
    ]
  ],
  ["FOR_EACH_VAL", "$SELECTED_CARD", "$SELECTED_CARDS", [
    ["LOG", "{{$ALIAS_N}} targeted {{$SELECTED_CARD.currentFace.name}}."],
    ["SET", "/cardById/{{$SELECTED_CARD.id}}/targeting/$PLAYER_N", true]
  ]]
]
```



# FOR_EACH_KEY_VAL

*Arguments*:
1. key_name (string starting with $)
2. val_name (string starting with $)
3. obj (object)
4. function (actionList)
5. sort_prop (string) (optional)
6. sort_order (string) (optional)

Iterates over the key-value pairs of an object, assigning the key to key_name and the value to val_name.

If sort_prop is provided, the list will be sorted by that property before iteration.

If sort_order is provided, it will be used to determine the sort order ("ASC" or "DESC").

*Returns*:
(any) The result of the successive calling of the function on each key-value pair.

*Example*:
```
[
  ["FOR_EACH_KEY_VAL", "$CARD_ID", "$CARD", "$GAME.cardById, [
    ["LOG", "{{$CARD_ID}}: {{$CARD.currentFace.name}}"]
  ]
]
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



# FOR_EACH_START_STOP_STEP

*Arguments*:
1. var_name (string starting with $)
2. start (number)
3. stop (number)
4. step (number)
5. function (actionList)

Iterates over the numbers from start to stop-1, incrementing by step each time. Assigns the current number to var_name.

*Returns*:
(any) The result of the successive calling of the function on each number.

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


# FOR_EACH_VAL

*Arguments*:
1. val_name (string starting with $)
2. list (list)
3. function (actionList)

Iterates over the values in the list, assigning each value to val_name.

*Returns*:
(any) The result of the successive calling of the function on each value.

*Example*:
```
[
  ["FOR_EACH_VAL", "$CARD", "$GAME.groupById.player1Deck.parentCards, [
    ["LOG", "{{$CARD.currentFace.name}} is in {{$GAME.groupById.player1Deck.label}}."]
  ]
]


# FUNCTION

*Arguments*:
First argument: function_name (string, all caps)
Next N arguments: the names of the new function arguments (string starting with $)
Last argument: code (actionList)

Defines a new function with the given name, arguments, and code. The function name must be all caps. The new function will persist across backend proccesses and can be called from any actionList or scope.

It is recommended that you define all functions in advance in gameDef.functions rather than using this built-in function.

*Returns*:
(game state) The game state with the new function defined.

*Example*:
```
[
  ["FUNCTION", "MY_FUNCTION", "$ARG1", "$ARG2", [
    ["LOG", "{{$ARG1}} and {{$ARG2}}"]
  ],
  ["MY_FUNCTION", "Hello", "World"]
]


# GET

*Arguments*:
1. key_list (list)

*Returns*:
(any) The value at the given key_list in the game state.

*Examples*:
```
["GET", ["cardById", "$ACTIVE_CARD_ID", "controller"]]
```
This is equivalent to:
```
"$GAME.cardById.$ACTIVE_CARD_ID.controller"
```


# GET_ALIAS

*Arguments*:
1. playerI (a playerI string such as "player1" or "player2")

*Returns*:
(string) The alias corresponding to playerI.



# GET_CARD

*Arguments*:
1. card_id (string)

*Returns*:
(card) The card with the given card_id.


# GET_CARD_ID

*Arguments*:
1. group_id (string)
2. stack_index (number)
3. card_index (number)

Returns the card id at the given card_index in the stack with the given group_id and stack_index. If the stack is null, it returns null.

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




# GET_INDEX

*Arguments*:
1. list (list)
2. value (number)

*Returns*:
(number) The index of the first occurrence of the given value in the list.


# GET_STACK_ID

*Arguments*:
1. group_id (string)
2. stack_index (number)

Returns the stack id at the given stack_index in the group with the given group_id. If the group is null, it returns null.

*Returns*:
(string) The stack id at the given index in the group.

*Examples*

To get the leftmost stack id in your play area (supposing it's a group with the id 'player1PlayArea'):
```
["GET_STACK_ID", "playArea", 0]
```
This is equivalent to:
```
"$GAME.groupById.{{$PLAYER_N}}Deck.stackIds.[0]"
```



# GREATER_EQUAL

*Arguments*:
1. lhs (number)
2. rhs (number)

*Returns*:
(boolean) The result of the >= operation. Null values are treated as 0.

*Examples*:
```
["GREATER_EQUAL", 5, 5] => true
["GREATER_EQUAL", 5, 4] => true
["GREATER_EQUAL", 5, 6] => false
["GREATER_EQUAL", 5, null] => false
["GREATER_EQUAL", null, 5] => false
["GREATER_EQUAL", null, null] => true
```


# GREATER_THAN

*Arguments*:
1. lhs (number)
2. rhs (number)

*Returns*:
(boolean) The result of the > operation. Null values are treated as 0.

*Examples*:
```
["GREATER_THAN", 5, 5] => false
["GREATER_THAN", 5, 4] => true
["GREATER_THAN", 5, 6] => false
["GREATER_THAN", 5, null] => true
["GREATER_THAN", null, 5] => false
["GREATER_THAN", null, null] => false
```


# INCREASE_VAL

*Arguments*:
1. path (string)
2. delta (number)

Increases the value at the given path by the given delta. If the current value at the given path is null, it is treated as 0.

*Returns*:
(game state) The game state with the value at the given path increased by the given delta.


# INCREASE_VAR

*Arguments*:
1. var_name (string starting with $)
2. delta (number)

Increases the value of the variable with the given name by the given delta. If the current value of the variable is null, it is treated as 0.

*Returns*:
(game state) The game state with the value of the variable with the given name increased by the given delta.


# IN_LIST

*Arguments*:
1. list (list)
2. member (any)

*Returns*:
(boolean) `true` if the member is in the list, `false` otherwise.


# IN_STRING

*Arguments*:
1. container (string)
2. containee (string)

*Returns*:
(boolean) `true` if the containee is a substring of the container, `false` otherwise. If container == containee, it returns true.


# JOIN_STRING

*Arguments*:
1. left (string)
2. right (string)

Concatenates the two strings together. If either string is null, it is treated as an empty string.

*Returns*:
(string) The result of the concatenation.


# LENGTH

*Arguments*:
1. string_or_list (string | list)

*Returns*:
(number) The length of the string or list.



# LESS_EQUAL

*Arguments*:
1. lhs (number)
2. rhs (number)

*Returns*:
(boolean) The result of the <= operation. Null values are treated as 0.

*Examples*:
```
["LESS_EQUAL", 5, 5] => true
["LESS_EQUAL", 5, 4] => false
["LESS_EQUAL", 5, 6] => true
["LESS_EQUAL", 5, null] => false
["LESS_EQUAL", null, 5] => true
["LESS_EQUAL", null, null] => true
```


# LESS_THAN

*Arguments*:
1. lhs (number)
2. rhs (number)

*Returns*:
(boolean) The result of the < operation. Null values are treated as 0.

*Examples*:
```
["LESS_THAN", 5, 5] => false
["LESS_THAN", 5, 4] => false
["LESS_THAN", 5, 6] => true
["LESS_THAN", 5, null] => false
["LESS_THAN", null, 5] => true
["LESS_THAN", null, null] => false
```


# LIST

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


# LOAD_CARDS

Handles the 'LOAD_CARDS' operation in the DragnCardsGame evaluation process.


# LOG

Handles the 'LOG' operation in the DragnCardsGame evaluation process.


# LOG_DEV

Handles the 'LOG_DEV' operation in the DragnCardsGame evaluation process.


# LOOK_AT

Handles the 'LOOK_AT' operation in the DragnCardsGame evaluation process.


# MOVE_CARD

Handles the 'MOVE_CARD' operation in the DragnCardsGame evaluation process.


# MOVE_STACK

Handles the 'MOVE_STACK' operation in the DragnCardsGame evaluation process.


# MOVE_STACKS

Handles the 'MOVE_STACKS' operation in the DragnCardsGame evaluation process.


# MULTIPLY

Handles the 'MULTIPLY' operation in the DragnCardsGame evaluation process.


# NEXT_PLAYER

Handles the 'NEXT_PLAYER' operation in the DragnCardsGame evaluation process.


# NOT

Handles the 'NOT' operation in the DragnCardsGame evaluation process.


# NOT_EQUAL

Handles the 'NOT_EQUAL' operation in the DragnCardsGame evaluation process.


# OBJ_GET_BY_PATH

Handles the 'OBJ_GET_BY_PATH' operation in the DragnCardsGame evaluation process.


# OBJ_GET_VAL

Handles the 'OBJ_GET_VAL' operation in the DragnCardsGame evaluation process.


# OBJ_SET_VAL

Handles the 'OBJ_SET_VAL' operation in the DragnCardsGame evaluation process.


# ONE_CARD

Handles the 'ONE_CARD' operation in the DragnCardsGame evaluation process.


# OR

Handles the 'OR' operation in the DragnCardsGame evaluation process.


# POINTER

Handles the 'POINTER' operation in the DragnCardsGame evaluation process.


# PREV

Handles the 'PREV' operation in the DragnCardsGame evaluation process.


# PROCESS_MAP

Handles the 'PROCESS_MAP' operation in the DragnCardsGame evaluation process.


# PROMPT

Handles the 'PROMPT' operation in the DragnCardsGame evaluation process.


# RANDOM_INT

Handles the 'RANDOM_INT' operation in the DragnCardsGame evaluation process.


# REMOVE_FROM_LIST_BY_VALUE

Handles the 'REMOVE_FROM_LIST_BY_VALUE' operation in the DragnCardsGame evaluation process.


# RESET_INDEX

Handles the 'RESET_INDEX' operation in the DragnCardsGame evaluation process.


# SET

Handles the 'SET' operation in the DragnCardsGame evaluation process.


# SET_LAYOUT

Handles the 'SET_LAYOUT' operation in the DragnCardsGame evaluation process.


# SHUFFLE_BOTTOM_X

Handles the 'SHUFFLE_BOTTOM_X' operation in the DragnCardsGame evaluation process.


# SHUFFLE_GROUP

Handles the 'SHUFFLE_GROUP' operation in the DragnCardsGame evaluation process.


# SHUFFLE_LIST

Handles the 'SHUFFLE_LIST' operation in the DragnCardsGame evaluation process.


# SHUFFLE_TOP_X

Handles the 'SHUFFLE_TOP_X' operation in the DragnCardsGame evaluation process.


# SUBSTRING

Handles the 'SUBSTRING' operation in the DragnCardsGame evaluation process.


# SUBTRACT

Handles the 'SUBTRACT' operation in the DragnCardsGame evaluation process.


# TARGET

Handles the 'TARGET' operation in the DragnCardsGame evaluation process.


# TRUE

Handles the 'TRUE' operation in the DragnCardsGame evaluation process.


# UNSET

Handles the 'UNSET' operation in the DragnCardsGame evaluation process.


# UPDATE_LAYOUT

Handles the 'UPDATE_LAYOUT' operation in the DragnCardsGame evaluation process.


# UPDATE_ROOM_NAME

Handles the 'UPDATE_ROOM_NAME' operation in the DragnCardsGame evaluation process.


# UPDATE_VAR

Handles the 'UPDATE_VAR' operation in the DragnCardsGame evaluation process.


# VAR

Handles the 'VAR' operation in the DragnCardsGame evaluation process.


# WHILE

Handles the 'WHILE' operation in the DragnCardsGame evaluation process.
