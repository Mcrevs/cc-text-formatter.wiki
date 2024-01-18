## `isString(str)`
Find out weather or not a table is a valid coloured string or not.

This function preforms high level test to check if the string is valid, it does **not** check the contents of the string or colouring.

* `str`: `table`

The table to check.

* returns: `boolean`

Weather or not the table is a valid coloured string.

## `createString(text)`
Create a coloured string from a raw string input.
An example input is `$f5Hello&f_ World!`.

* `text`: `string`

The string to be converted to a coloured string.

* returns: coloured string

The coloured string corresponding to the input string

## `write(str[, monitor])`
Writes a single line of coloured text at the current cursor position. Default foreground an background colours are taken from the current colours of the monitor.

* `str`: coloured string

The coloured string to display on the screen.

* `monitor`: term or `nil`

The monitor to display the text on. defaults to `term`.

## `length(str)`
Gets the length of a coloured string.

* `str`: coloured string

The coloured string to get the length of.

* returns: `number`

The length of the coloured string.

## `sub(str, i, j)`
Get a substring of a coloured string. It is a coloured string's equivalent to `string.sub(str, i, j)`

* `str`: coloured string

The source coloured string to get the string from.

* `i`: `number`

* `j`: `number`

* returns: coloured string

The substring.

## `join(str1, str2)`
Joins two coloured strings together, with `str1` first and `str2` second.

* `str1`: coloured string

The first coloured string to be joined.

* `str2`: coloured string

The second coloured string to be joined.

* returns: coloured string

The two coloured strings joined together.

## split(str, width[, backtrack])
Split a coloured string into a list of coloured strings based off of control characters such as `\n` and a maximum line width. This function attempts to keep words on one line.

* `str`: coloured string

The coloured string to split across multiple lines

* `width`: `number`

The maximum width that a line can be.

* `backtrack`: `number` or `nil`

The maximum space that can be left at the end of a line. Use 0 to always break words. Defaults to a value based off of the width.

* returns: list of coloured strings

A list of coloured strings with each coloured string representing one line of text.

## `local function align(str, width[, alignment][, padding][, fill])`
Align a coloured string horizontally.

* `str`: coloured string

The string to align.

* `width`: `number`

The width of the area that the text should be aligned to.

* `alignment`: `"left"` or `"centre"` or `"right"` or `nil`

How to align the text. Defaults to `"left"`.

* `padding`: `string`

The character to pad the string with, must be one character long. Defaults to `" "`.

* `fill`: `boolean`

Weather or not to fill to the right of the string with the character to fill up the whole width.

* returns: coloured string

The aligned coloured string.

## alignLines(lines, width, alignment, padding, fill)
Align a list of coloured strings horizontally. It just runs `align` on each line.

* `str`: list of coloured strings

The list of strings to align.

* `width`: `number`

The width of the area that the text should be aligned to.

* `alignment`: `"left"` or `"centre"` or `"right"` or `nil`

How to align the text. Defaults to `"left"`.

* `padding`: `string`

The character to pad the string with, must be one character long. Defaults to `" "`.

* `fill`: `boolean`

Weather or not to fill to the right of the string with the character to fill up the whole width.

* returns: list of coloured strings

The aligned list of coloured strings.

## print(str[, monitor])
Print a string to the screen. It uses the coloured text format, always starts on a new line and scrolls the monitor if necessary. It is the equivalent of the `print` function but for coloured text.

* `str`: `string`

* `monitor`: term or `nil`

The monitor to display the text on. defaults to `term`.