ScriptCards contains a large array of [[Settings|ScriptCards-Settings]] that control the behavior and visual style of the output card. These include things like the title of the card, the background colors used for various portions of the card, the content of the left and right subtitle blocks, the tokens displayed in the emote (if any), the emote text, etc.

A --# statement is used to update these settings from the default values for the currently running script.  A full list of these setting values is included below.

Syntax: `--#<SettingName>|[Setting Value]`

Produces Output: `No`

For settings statements, the Tag determines the setting that will be updated, while the Content determines the value that will be stored in that setting.

Content portions can include roll variables (see --= lines) and can be used multiple times in a script. The last execution of a setting line will be the one used when the card output is generated.

### Setting Scopes

There are two scopes for settings: `global` and `per-line`.

_**Global**_ settings impact the entire card, no matter where in the script they are set. A good example here is the `whisper` setting, used to control who sees the output of the card. Setting this value multiple times in a script will result in the value that gets executed last taking priority over any other values.

Global settings examples:
```
  --#title|Magic Missile
  --#leftsub|Level 1 Spell
  --#rightsub|Force Damage
```
The three examples above set the `title`, `leftsub`, and `rightsub` values for the card to the content value for the line.

_**Per-Line**_ settings impact only subsequently processed statements and can thus be changed with every line if desired.

Examples:
```
  --#diceFontSize|5em
  --#noRollHighlight|1
```
### Other Setting Notes

_**On/Off Values**_
Many settings are toggles, meaning they are either on or off. In these cases, a value of 0 indicates that the setting is off, and a value of 1 indicates that it is active.

_**Color Settings**_
Some settings represent the colors used in the output of the script. In these cases, colors should be specified in one of the following formats:
* A three-character hex value (F00 for red)
* A six-character hex value (FF0000 for red)
* An eight-character hex value (FF000088 for semi-transparent red)

If a fully qualified hex value is used (ie, #00ff00) that will also be accepted. If the content is blank, the color will be set to #00000000 (black, transparent) 
