<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Fundamentals of Professional Activity](../../) &nbsp; / &nbsp; **Lab 6**

# Interrupt a running counter

`BCOMP` &nbsp; `Interrupts` &nbsp; `Bitwise operations` &nbsp; `Variant 3484`

The main loop decrements X at `0x02D`. Device events interrupt that loop, and the handler depends on the device.

- **Device 1** computes `−6X + 2` for output.
- **Device 3** works with the low four bits of the device data and X.

[Open the interrupt report](report.docx)

For each trace, mark the value of X before the interrupt and the first instruction after control returns. Compare the path with the polling loop in [Lab 5](../Lab5/).

---

[← Lab 5](../Lab5/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 7 →](../Lab7/)
