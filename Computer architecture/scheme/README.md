<img src="../../.github/art/north.svg" width="18" alt=""> [ITMO](../../) &nbsp; / &nbsp; [Computer Architecture](../) &nbsp; / &nbsp; **Lab 3**

# What happens when D1 wraps to zero?

`M68K` &nbsp; `ADD.L` &nbsp; `Control store` &nbsp; `Register transfer`

Start with `D0 = 0x00000001` and `D1 = 0xFFFFFFFF`. Executing `ADD.L D0, D1` leaves D0 unchanged. D1 becomes zero, and the zero and carry flags turn on.

[![Four ticks through the M68K datapath](https://raw.githubusercontent.com/Ar0xT/csa-lab3-schematic/main/assets/add-long.svg)](https://github.com/Ar0xT/csa-lab3-schematic#readme)

| Row | Transfer |
| :--- | :--- |
| `0` | Fetch the instruction word into IR and advance PC by two bytes. |
| `1` | Decode IR and select row 2. |
| `2` | Read D0 and D1 into the source and destination latches. |
| `3` | Add the operands, write D1 and update the status flags. |

Compare the immediate form of `ADD.L`. Row 4 loads the immediate operand and then reuses row 3. Both forms take four ticks.

[Project repository](https://github.com/Ar0xT/csa-lab3-schematic) · [Editable diagram](https://github.com/Ar0xT/csa-lab3-schematic/blob/main/m68k-schematic.drawio) · [Control table](https://github.com/Ar0xT/csa-lab3-schematic/blob/main/microcode-table.xlsx)

The linked project has its [own usage terms](https://github.com/Ar0xT/csa-lab3-schematic/blob/main/LICENSE).

---

[↑ Computer Architecture](../) &nbsp; · &nbsp; [All courses](../../)
