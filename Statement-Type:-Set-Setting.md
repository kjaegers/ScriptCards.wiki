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

## Available Settings
### Overall/ Admin Settings
| Name | Effect/Use | Default Value | Type |
| --- | --- | --- | --- |
| hideCard | If set to any non-default value, the entire card output will be suppressed | 0 | Global |
| whisper | Comma separated list of who to whisper the output to. Use "gm" for GMs and "self" for the sender | none | Global |
| showFromForNonWhispers | If set to a non-zero value, will include the sender on cards that aren't whispered | 0 | Global |
| reentrant | Used to name a script for re-entrant button use | 0 | Global |
| parameterDelimiter | Specify the character sequence used to separate parameters in various calls (defaults is semi-colon (;)) (1.6.7+) | none | Per-Line |
| executionLimit | Maximum number of script lines the interpreter will try to execute. This prevents "infinite loop" sandbox crashes | 40000 | Global |
| deferralCharacter | Changes the meta script deferral sequence to the specified value | ^ | Per-Line |
| debug | If set to a non-zero value, will output lots (and LOTS) of information to the API console log about the running script. Useful for troubleshooting. | 0 | Per-Line |
| timezone | IANA Specifier for the local time zone, used in system/date functions | America/New_York | Per-Line |
| overrideTemplate | Allows a user to specify one of the templates provided by Keith Curtis' Supernotes mod, which will cause ScriptCards to ignore most of the visual output settings from this section in favor of the Supernotes template. | none | Global |
| concatenationCharacter | Changes the character used to identify a concatenation (append) operation from a standard assignment operation. Example: --#concatenationCharacter|_  --&test|A quick brown fox  --&test|_ jumped over the lazy dog.  --+Output:|[&test]  would display:    Output: A quick brown fox jumped over the lazy dog. | + | Per-Line |

### Selection Settings
| Name | Effect/Use | Default Value | Type |
| --- | --- | --- | --- |
| activePage | If set to a page ID, will be used for [*P:] attribute references. The "playerpage" string can be used to retrieve the current player ribbon page. | empty | Per-Line |
| sourceToken | Token ID of the Source character. Will be displayed in the left portion of the emote area if specified, and will be used for referencing attributes. | None | Per-Line |
| targetToken | Token ID of the Target character. Will be displayed in the right portion of the emote area if specified, and will be used for referencing attributes. | None | Per-Line |

### Title Settings
| Name | Effect/Use | Default Value | Type |
| --- | --- | --- | --- |
| hideTitleCard | If set to any non-default value, the top portion of the card (title and subtitle area) will not be included on the output | 0 | Global |
| titleCardBackground | A hex color code representing the background color of the title area. | #1c6ea4 | Global |
| titlecardBackgroundImage | Specify an image (content for a CSS background-image tag) for the title card area. Example: --#titlecardbackground\|url('https://s3.amazonaws.com/files.d20.io/images/248538196/c9xft1A2jWNqOkBsxQwyLQ/max.jpg?1633278017'); background-size: 100% 100%; background-repeat: no-repeat; | none | Global |
| titleFontLineHeight | Line spacing on the title area | 1.2em | Global |
| titleFontFace | Name of the font used on the title area | Contrail One | Global |
| titleFontSize | Size of the title font | 1.2em | Global |
| titleFontColor | Color of the text on the card title | #FFFFFF | Global |
| titleCardBottomBorder | Border CSS specifier for the bottom of the title card area | 2px solid #444444; | Global |
| titleCardGradient | If set to non-zero value, will place a vertical gradient on the title card area. Using the SC-Utility script is highly encouraged as it makes setting gradients very easy (along with tons of other benefits). Example 1: --#titlecardbackgroundimage| linear-gradient( to right, Lavender, MediumPurple, Indigo ); Example 2: --#titlecardbackgroundimage\|radial-gradient( ellipse farthest-side at left top, LightGreen, MediumSeaGreen, DarkOliveGreen ). | 0 | Global |
| title | Text displayed in the title area of the card | ScriptCards | Global |

### Subtitle Settings
| Name | Effect/Use | Default Value | Type |
| --- | --- | --- | --- |
| subtitleFontFace | Name of the font used on the subtitle sections | Tahoma | Global |
| subtitleFontSize | Size of the subtitle font | 13px | Global |
| subtitleFontColor | Color of the text in the subtitle areas | #FFFFFF | Global |
| subtitleSeparator | The character(s) that will be placed between leftsub and rightsub | ♦ | Global |
| leftSub | Subtitle text. Will be centered if rightsub isn’t specified, otherwise will be offset to the left with a separator between leftsub and rightsub. | None (Empty) | Global |
| rightSub | Subtitle text. Will be centered if leftsub isn’t specified, otherwise will be offset to the right with a separator between leftsub and rightsub. | None (Empty) | Global |

### Emote Settings
| Name | Effect/Use | Default Value | Type |
| --- | --- | --- | --- |
| emoteState | If set to anything other than "visible", the emote portion of the card will not be displayed | visible | Global |
| emoteBackground | Background color of the emote area | #f5f5ba | Global |
| emoteFontWeight | Font weight for the font in the emote area | bold | Global |
| emoteFont | Name of the font used in emote area (above the title of the output card) | font-family: Georgia, serif; font-weight: bold; | Global |
| emoteFontSize | Size of the font used in the emote area | 14px | Global |
| emoteFontColor | Color of the font in the emote area | None (Empty) | Global |
| emoteSourceTokenSize | Specify the size of the Source Token image (left side image) in pixels. NOTE: Do not include the "px" on the end like other size settings as the script automatically adds "px" after the number. Image of example usage: https://cdn.discordapp.com/attachments/855799249366155284/1109262372239056927/sc_tokensizes.png | 50 | Global |
| emoteTargetTokenSize | Specify the size of the Target Token image (right side image) in pixels. NOTE: Do not include the "px" on the end like other size settings as the script automatically adds "px" after the number. Image of example usage: https://cdn.discordapp.com/attachments/855799249366155284/1109262372239056927/sc_tokensizes.png | 50 | Global |
| emoteSourceTokenOverride | Specify the URL of the image that will override the avatar that represents the Source Token (left side image) in the emote section, if emoteState is set to display the emote section. | 0 | Global |
| emoteTargetTokenOverride | Specify the URL of the image that will override the avatar that represents the Target Token (right side image) in the emote section, if emoteState is set to display the emote section. | 0 | Global |
| emoteText | Text to display in the emote portion of the card | None (Empty) | Global |

### Main Description Settings
| Name | Effect/Use | Default Value | Type |
| --- | --- | --- | --- |
| evenRowBackground | Hex code for the background color for even rows | #eeeeee | Per-Line |
| oddRowBackground | Hex code for the background color for odd rows | #d0e4f5 | Per-Line |
| bodyBackgroundImage | Specify an image (content for a CSS background-image tag) for the body area | none | Global |
| evenRowBackgroundImage | Specify an image (content for a CSS background-image tag) for the even card rows Example: --#evenRowBackgroundImage\|url('https://s3.amazonaws.com/files.d20.io/images/248538196/c9xft1A2jWNqOkBsxQwyLQ/max.jpg?1633278017'); background-size: 100% 100%; background-repeat: no-repeat; | none | Per-Line |
| oddRowBackgroundImage | Specify an image (content for a CSS background-image tag) for the odd card rows Example: --#oddRowBackgroundImage\|url('https://s3.amazonaws.com/files.d20.io/images/248538196/c9xft1A2jWNqOkBsxQwyLQ/max.jpg?1633278017'); background-size: 100% 100%; background-repeat: no-repeat; | none | Per-Line |
| LineHeight | Vertical size of each line on the output card | normal | Per-Line |
| bodyFontFace | Name of the font used in the card rows | Helvetica | Global |
| bodyFontSize | Size of the text in the card rows | 14px | Global |
| evenRowFontColor | Hex code for the text color for even rows | #000000 | Per-Line |
| oddRowFontColor | Hex code for the text color for odd rows | #000000 | Per-Line |
| tableBGcolor | Background color of the whole card. Normally not visible | #EEEEEE | Global |
| tableBorder | Color of the border that surrounds the whole card | 2px solid #000000; | Global |
| tableBorderRadius | CSS specifier for how rounded the borders of the output card are. Use "0px;" for square borders | 6px; | Global |
| tableShadow | CSS specifier for the drop shadow under the output card | 5px 3px 3px 0px #aaa; | Global |

### Dice Roll Settings
| Name | Effect/Use | Default Value | Type |
| --- | --- | --- | --- |
| rollHilightLineHeight | Determines the height of the hilight box placed around roll results (1.4.2+) | 1.0em | Per-Line |
| diceFontSize | Size of the dice created with the [d4] [d6], etc. formatting markers | 3.0em | Per-Line |
| diceFontColor | Color of the dice created with the [d4] [d6], etc. formatting markers | #1C6EA4 | Per-Line |
| rollHilightcolorboth | Background box hilight color if both a 1 and a max on the die are rolled (1.4.4+) | #8FA4D4 | Per-Line |
| rollHilightColorCrit | Background box hilight color if the maximum number on the die was rolled (1.4.4+) | #88CC88 | Per-Line |
| rollHilightColorFumble | Background box hilight color if a 1 was rolled (1.4.4+) | #FFAAAA | Per-Line |
| rollHilightColorNormal | Background box hilight color if neither a 1 or a max on the die are rolled (1.4.4+) | #FFFEA2 | Per-Line |
| noMinMaxHighlight | If set to anything other than "0", rolls will not display crit/fumble/mixed highlight colors. | 0 | Per-Line |
| noRollHighlight | If set to anything other than "0", rolls will not be formatted (plain numbers) but will still get a tooltip with details | 0 | Per-Line |
| allowPlainTextInRolls | If set to a non-zero value, plain character text in rolls will be copied to the roll text | 0 | Per-Line |
| disableInlineFormatting | If set to a non-zero value, inline formatting (bold, italics, color, text alignment, etc.) will not be performed on --+ lines | 0 | Per-Line |
| disableRollProcessing | If set to a non-zero value, --= lines will not process dice rolls strings | 0 | Per-Line |
| roundUp | If set to a non-default value, integer division will round up instead of down | 0 | Per-Line |
| useHollowDice | If set to a non-zero value, the hollow/outline versions of the dice fonts will be used | 0 | Per-Line |
| explodingonesandaces | If set to 1, rerolls on exploding dice will be figured into the Ones and Aces properties of the roll | 0 | Per-Line |

### Button Settings
| Name | Effect/Use | Default Value | Type |
| --- | --- | --- | --- |
| buttonBackground | Background color for buttons created with [button][/button] | #1C6EA4 | Per-Line |
| buttonBackgroundImage | A CSS specifier for a background image to use for buttons (i.e. url(...);) Example: --#buttonBackgroundImage\|url('https://s3.amazonaws.com/files.d20.io/images/248538196/c9xft1A2jWNqOkBsxQwyLQ/max.jpg?1633278017'); background-size: 100% 100%; background-repeat: no-repeat; | empty | Per-Line |
| buttonFontSize | Text size for captions on buttons created with [button][/button] | x-small | Per-Line |
| buttonFontFace | Font Family specifier for captions on buttons created with [button][/button] | Tahoma | Per-Line |
| buttonTextColor | Text color of labels on buttons created with [button][/button] | #FFFFFF | Per-Line |
| buttonPadding | Set the size of the padding area around buttons | 5px | Per-Line |
| buttonBorderColor | Border (outline) color for buttons created with [button][/button] | #999999 | Per-Line |