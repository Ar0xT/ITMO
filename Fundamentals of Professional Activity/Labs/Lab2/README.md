<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Fundamentals of Professional Activity](../../) &nbsp; / &nbsp; **Lab 2**

# Recover the accumulator expression

`BCOMP` &nbsp; `Instruction tracing` &nbsp; `CSV` &nbsp; `Variant 4651`

Start at address `0x193`. The program loads A, subtracts B and stores a temporary result before combining it with C. The final expression is `C OR (A − B)`, where OR is bitwise.

[Annotated listing](Lab2_OPD.docx) · [Trace table](Tracing.csv)

## Read the trace

Follow AC through `LD` and `SUB`. At the first `ST`, write the temporary value next to address `0x19C`. Check why clearing AC no longer loses the difference. The result is stored at `0x19F`.

[Simulator files](untitled/src/main/java/) · [Java exercises](untitled1/src/main/java/) · [Game source](untitled2/src/main/java/Game.java)

---

[← Lab 1](../Lab1/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 3 →](../Lab3/)
