### Memory

|Command|Description|Arguments|
|-|-|-|
|`R`|turn right cube face clockwise 90&deg;|number of turns|
|`L`|turn left cube face clockwise 90&deg;|number of turns|
|`U`|turn top cube face clockwise 90&deg;|number of turns|
|`D`|turn bottom cube face clockwise 90&deg;|number of turns|
|`F`|turn front cube face clockwise 90&deg;|number of turns|
|`B`|turn back cube face clockwise 90&deg;|number of turns|
|`M`|turn the middle face (left-oriented) clockwise 90&deg;|number of turns|
|`E`|turn the middle face (down-oriented) clockwise 90&deg;|number of turns|
|`S`|turn the middle face (front-oriented) clockwise 90&deg;|number of turns|

Face turns may also be called with a Unicode subscript number (or a combination of numbers) from bytes 0x10 through 0x19 of [Cubically's code page](https://github.com/aaronryank/cubically/wiki/Code-page). For more information, see [Inner layer turns](https://github.com/aaronryank/cubically/wiki/Inner-layer-turns).

### General/math

|Command|Description|Arguments|
|-|-|-|
|`&`|exit if specified face sum/value is truthy|face index (0-7)|
|`+`|add all values of specified face together, add to notepad value, write result on notepad|^|
|`-`|add all values of specified face together, subtract from notepad value, write result on notepad|^|
|`*`|add all values of specified face together, multiply by notepad value, write result on notepad|^|
|`/`|add all values of specified face together, divide notepad value by, write result on notepad|^|
|`_`|set notepad to (notepad modulo faceval)|^|
|`^`|set the notepad value to `pow(notepad, faceval)`|^|
|`=`|compare notepad and specified face for equality, write result on notepad|^|
|`<`|set the notepad to (notepad < faceval)|^|
|`>`|set the notepad to (notepad > faceval)|^|
|<code>&#x22bb;</code>|set the notepad to (notepad XOR faceval)|^|
|<code>&laquo;</code>|set the notepad to (notepad << faceval)|^|
|<code>&raquo;</code>|set the notepad to (notepad >> faceval)|^|
|`\|` set the notepad to (notepad | faceval) where `\|` represents the bitwise OR|^|
|`:`|set notepad to specified face|^|

### I/O

|Command|Description|Arguments|
|-|-|-|
|`@`|add all values of specified face together, print as ASCII|face index (0-7)|
|`%`|add all values of specified face together, print as decimal|^|
|`$`|input integer, store in input buffer (index 7)|anything or nothing|
|`~`|input character, store in input buffer (index 7)|anything or nothing|

### Loops

|Command|Description|Arguments|
|-|-|-|
|`(`|create jump point with arguments. if none, create a point that can be jumped to freely. with face indexes, create a point that can be jumped to if any provided face has a truthy sum.|any number of face indexes (0-7)|
|`)`|jump back to previous jump point with arguments. if none, jump back if previous jump point can be jumped to. with face indexes, jump to previous point if both it can be jumped to and if every provided face has a truthy sum.|^|

A better explanation of loops:

 - `(...)` will be an infinite loop.
 - `(0...)` loops as long as the top face has a nonzero sum.
 - `(12...)34` is a loop as long as both `1 || 2` and `3 || 4` is truthy. (numbers are face indexes)

### Conditionals

|Command|Description|Arguments|
|-|-|-|
|`?`|execute next command or code block if specified face is truthy|face index (0-7)|
|`!`|execute next command or code block if specified face is falsy. also can be used as if-else statement as specified below|face index (0-7) or nothing|
|`{`|open a code block|nothing|
|`}`|close a code block|nothing|

`!` can also be used as if-else as shown below. This code is equivalent to `if (face 6 is truthy) { ... } else { ... }`

    ?6{...}!{...}

# Experimental commands

These commands are not guaranteed to stay in Cubically; they will be removed if more important commands need to be added.

|Command|Description|Arguments|
|-|-|-|
|`"`|set notepad to (notepad bitwise-and faceval)|^|
