<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Fundamentals of Professional Activity](../../) &nbsp; / &nbsp; **Lab 7**

# Implement MADD in microcode

`BCOMP` &nbsp; `Microprogramming` &nbsp; `NZVC` &nbsp; `Variant 8318`

[Open the microprogram and register trace](Lab7.docx)

The test case starts with `AC = 0x0001` and `MEM[0x02D1] = 0x0002`. Follow the instruction `0x92D1` through the microprogram.

| Microaddress | Action |
| :--- | :--- |
| `3D` | Test bit 12 of the command register and select the new path. |
| `E0` | Add AC and DR, store the sum in DR and update NZVC. |
| `E1` | Write DR to the memory address in AR. |
| `E2` | Jump to the interrupt sequence at `C4`. |

The expected memory result is `0x0003`. Compare that destination with the register write in the [M68K example](../../../Computer%20architecture/scheme/).

---

[← Lab 6](../Lab6/) &nbsp; · &nbsp; [Course index](../../)
