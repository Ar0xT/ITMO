# How ADD.L runs

The steps for `ADD.L D0, D1` on the processor from [csa-lab3-schematic](https://github.com/Ar0xT/csa-lab3-schematic). The row numbers are from its [microcode table](https://github.com/Ar0xT/csa-lab3-schematic/blob/main/microcode-table.xlsx).

| Row | What happens |
| --- | --- |
| 0 | The instruction is loaded into IR, and PC moves forward two bytes |
| 1 | IR is decoded, and row 2 is chosen |
| 2 | D0 and D1 are read |
| 3 | The sum is written to D1, and the flags are updated |

For example, if D0 is `0x00000001` and D1 is `0xFFFFFFFF`, D1 becomes 0, and the zero and carry flags are set.
