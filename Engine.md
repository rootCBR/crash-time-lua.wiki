# Functions

## `TextOut(text)`

Returns: TBD

Displays a custom text message in the game HUD.

### Parameters

#### `text`

Type: `string`

Custom text to be displayed.  
Can be a localization text ID, e.g. `"[258]"`.

## `TextOut(textId)`

Returns: TBD

Displays a localized text message in the game HUD.

### Parameters

#### `textId`

Type: `number`

Index of the localization text to be displayed. Must match one of the IDs from `TexteDB` database table.

## `MsgOut(text)`

Returns: TBD

Prints a custom text message in the attached console window. Only available in debug executables.

### Parameters

#### `text`

Type: `string`

Text to be printed.