See the [[Referencing|Referencing]] section for information on referencing variable content in statements

ScriptCards supports two types of variables: **Roll Variables** and **String Variables**. Either type can be used in a conditional statement or use to substitute their value into the tag or content portion of other statements. For both types of variables, variable names are case sensitive. Roll Variables and String variables are completely separate internally, so it is possible to use the exact same name for both a Roll Variable and a String Variable; however, doing so will likely result in confusion when looking at the script later, so it is not a recommended practice.

## Roll Variables
A roll variable is used to store the results of dice rolls or math calculations when more than just the final resultant value is important. Roll Variables are set via the statement or the referencing structure, and are processed by the ScriptCards roll parser.

```
--=AttackRoll|1d20 + @{selected|strength_mod} [STR] + @{selected|pb} [PROF]
--+Result|[$AttackRoll]
```

In this case, we are creating a roll variable called `AttackRoll`. The content portion of the roll will be passed to the ScriptCards roll processor, which will roll 1d20 and add two modifiers, storing the result in the `AttackRoll` variable. The roll parser will store extra information about the roll to various components of the `AttackRoll` variable, including the text passed to the parser, a formatted version of the result in a hover-over text box, and details on each die rolled.

A Roll Variable is referenced using the structure `[$VariableName]`. See the [[Referencing|Referencing]] for all of the additional information retrievable from a Roll Variable.

## String Variables
String Variables are assigned with the statement `--&` and are referenced using the `[&VariableName]` notation. 

Example:

```
  --&FlavorText|You are standing in an open field west of a white house.
  --+Location|[&FlavorText]
```

A string variable can contain just about any text, however there are some character sequences that will be misinterpreted by the Roll20 chat server. In that case, it is necessary to build the string variable in multiple pieces. This trick can also be useful when you want to use some character sequences in strings or output that would be clobbered by the chat server for example `[[`, which the chat server will interpret as an Inline Roll.

This can be accomplished by splitting the string into pieces during its creation. For example:

```
  --&QB|? --&QB|+{ --&QE|}
  --&AB|@ --&AB|+{
  --&TB|& --&TB|+# --&TB|+64 --&TB|+; --&TB|+{
  --&BED|& --&BED|+# --&BED|+128719;
  --&CLOCK|& --&CLOCK|+# --&CLOCK|+128336;
  --&SPACE|X X --&SPACE|[&SPACE(1,1)]
  --&obrac|[ --&cbrac|]
```

The code above defines several strings that are generally useful in scripts. `&QB` (built in two parts), `?` and `{` can be used to initiate a roll query as part of a button without the chat server asking the question when the overall script is run. `&AB` is similarly used for attribute references, while shows an example of escaping an HTML sequence that would be replaced by the chat server incorrectly.

The `&BED` and `&CLOCK` strings use HTML escaping to assign emojis to strings, while uses a substring reference to create a variable that just includes a space (since a space at the end of a line, including a variable assignment will be stripped out by the parser). Finally `&obrac` and `&cbrac` and are opening and closing brackets to allow for `[[` type structures.

## Predefined String Variables
There are a handful of variables assigned automatically when a ScriptCard is executed that can be used in your script to retrieve information about some game conditions when the script was executed:

| Variable | Value |
| --- | --- |
| SendingPlayerID | Contains the object ID of the player that sent the macro |
| SendingPlayerName | Contains the display name of the player |
| SendingPlayerColor | Contains the color code associated with the player |
| SenginPlayerSpeakingAs | The contents of the "Speaking As" dropdown windows |
| SendingPlayerIsGM | Contains 1 if the player is a GM, and 0 if the player is not |
