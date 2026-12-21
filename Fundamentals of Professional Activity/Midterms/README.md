<img src="../../.github/art/north.svg" width="18" alt=""> [ITMO](../../) &nbsp; / &nbsp; [Fundamentals of Professional Activity](../) &nbsp; / &nbsp; **Midterm 3**

# Unpack signed nine-bit integers

`BCOMP` &nbsp; `Packed data` &nbsp; `32-bit arithmetic`

[Open the midterm](Ruzbezh3.docx)

The input array starts at `0x6C4` and contains 24 signed nine-bit values. Each output is a 32-bit value of `13 × M[i] + 162`. The destination starts at `0x400`.

Separate extraction from arithmetic. For example, `0x100` represents −256 in nine-bit two’s complement. Substitution gives −3,166. Compare the low and high words in the result table.

[Array addressing](../Labs/Lab3/) · [Subroutine calls](../Labs/Lab4/)

---

[↑ Fundamentals of Professional Activity](../) &nbsp; · &nbsp; [All courses](../../)
