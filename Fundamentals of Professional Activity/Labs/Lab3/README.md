<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Fundamentals of Professional Activity](../../) &nbsp; / &nbsp; **Lab 3**

# Walk an array backwards

`BCOMP` &nbsp; `Assembly` &nbsp; `XLSX` &nbsp; `Variant 6623`

The program builds the address just beyond the array, then decrements the pointer before loading each word.

## First iteration

The base is `0x02F5` and the length is three. Their sum, `0x02F8`, is stored at `0x2E1`. The first auto-decrement load should therefore read `0x02F7`. Compare that prediction with the trace before moving to the loop instruction.

[Report](Lab3%20%28Repaired%29.docx) · [Second report copy](Lab3%20%28Repaired%29%20-%20Copy.docx) · [Trace workbook](lab3Tracing.csv.xlsx)

---

[← Lab 2](../Lab2/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 4 →](../Lab4/)
