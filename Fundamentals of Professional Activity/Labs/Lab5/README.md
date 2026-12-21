<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Fundamentals of Professional Activity](../../) &nbsp; / &nbsp; **Lab 5**

# Move characters through device ports

`BCOMP` &nbsp; `Assembly` &nbsp; `KOI-8` &nbsp; `Variant 2484`

The program sends a four-character message packed into memory words. It waits for the output device to become ready and stops at a null byte.

## Follow one word

Use [the program](program.txt) and [the trace](tracing.csv) together. Locate the pointer increment, identify which byte is sent first and check when the program tests for the terminator.

| Material | Purpose |
| :--- | :--- |
| [Report](report.docx) | Character encodings, listing and trace |
| [Additional assembly](dop.asm) | Keypad input and display logic |
| [Quick reference](CHEAT_SHEET.md) | Device ports, key codes, masks and output encoding |

---

[← Lab 4](../Lab4/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 6 →](../Lab6/)
