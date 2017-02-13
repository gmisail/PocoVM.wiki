# Pocobyte Reference

| Program        | Function           | Description  |
| ------------- |:-------------:| -----:|
| 0     | 000 | Clears the screen |
| 1      | 001      |  Draws a pixel to the screen, using the `a` and `b` buffers as the x and y coordinates. |
| 3 | {value}{buffer} e.g. 01a    | Sets the buffer (`a` in the example), to a value (`01` in the example) |
| 4     | {buffer}2{buffer} e.g. a2b | Sets the first buffer to the second buffer (`a` = `b`) |
|5  | 000 | Adds the `a` and `b` buffers, and outputs it to the `c` buffer.|
|5  | 001 | Subtracts from `b` from the `a` buffer, and outputs it to the `c` buffer.|
|5  | 002 | Multiplies the `a` and `b` buffers, and outputs it to the `c` buffer.|
|5  | 003 | Divides `a` by the `b` buffer, and outputs it to the `c` buffer.|
|6  | {value} 0 | Sets {value} to the name of the function, and begins the function 'polling'. Everything between this and its sister 6x{value}1 call will be included in the function. |
|6  | {value}1 | Ends the function polling. |
|6  | {value}2 | Calls the function located in {value} |
|7  | {value}0 | Loops the function located in {value} forever. Useful for games and applications. Acts as a `game loop`|

# PASM (PocoAssembly) Reference

| Keyword        | Bytecode     | 
| ------------- |:-------------:|
| CLR | 0x000 |
| PIX | 1x001 |
| VAR {buffer} {value}| 3x{value}{buffer} |
| docs not complete... | ... |

