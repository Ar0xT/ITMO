<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Fundamentals of Professional Activity](../../) &nbsp; / &nbsp; **Lab 4**

# Trace a subroutine call

`BCOMP` &nbsp; `Stack` &nbsp; `Machine code` &nbsp; `Variant 8347`

[Machine words](Program.txt) · [Annotated report](report%20.docx)

Start with the call at `0x5A6` in the first block. The second block starts at `0x6BF`.

| Address | What to track |
| :--- | :--- |
| `0x5A4` | Load the value of Y from `0x5BA`. |
| `0x5A5` | Push the argument and note the stack pointer. |
| `0x5A6` | Follow the call into the second block. |
| `0x5A7` | Pop the result into AC. |
| `0x5A8` | Add the running total stored at `0x5BC`. |

Find the other two calls in the listing. Compare the instructions immediately before each one.

---

[← Lab 3](../Lab3/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 5 →](../Lab5/)
