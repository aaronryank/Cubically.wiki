Cubically's syntax is simple:

    X2Y37
    X      set command to X
     2     call X with argument 2
      Y    set command to Y
       3   call Y with argument 3
        7  call Y with argument 4

A non-digit (outside of ASCII 0x30 - 0x39) in the source code will set the command to that character. Each integer will execute the previous command, using that integer as an argument. There is no way to pass a value outside the range `0..9` to a command.

For example, `Y0` executes the command `Y` with argument `0`. `Y015` executes `Y` with `0`, then with `1`, then with `5`.

Certain commands can be executed implicitly (with no arguments), and are called immediately. Other commands can either be called implicitly or with arguments, and have different behavior depending on which us used. See [Commands](Commands) for more info.

Face turns can have subscripts and superscripts attached to them. For example, <code>R&#x00b9;2</code> would call the command <code>R&#x00b9;</code> with argument `2`, as apposed to the command `R` with argument <code>&#x00b9;</code> and then `2`. For more information, see [Inner layer turns](Inner-layer-turns).

If a double-struck number (SBCS 0x90 - 0x99) is present, the command it is attached to will be called with the face value of the face whose index is specified by the double-struck number.
