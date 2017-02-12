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
|6  | {value} | Adds the `a` and `b` buffers, and outputs it to the `c` buffer.|