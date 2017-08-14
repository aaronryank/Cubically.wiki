A non-integer in the source code will set the command to that character. Each integer will execute the previous command, using that integer as an argument. There is no way to pass a value outside the range `0..9` to a command.

For example, `Y0` executes the command `Y` with argument `0`. `Y015` executes `Y` with `0`, then with `1`, then with `5`.

Certain commands can be executed with no arguments (called implicit commands), and are called when another command is read, such as `$` (read integer as input). See [Commands](Commands) for more info.
