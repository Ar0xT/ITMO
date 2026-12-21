<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Computer Science](../../) &nbsp; / &nbsp; **Lab 4 · Java**

# A second schedule parser

`Java` &nbsp; `Binary I/O` &nbsp; `TOML` &nbsp; `HCL`

Compare this implementation with the [Python project](../Lab4/). The Java code separates the model, parser and binary I/O into packages.

| Task | Entry point | What to follow |
| :--- | :--- | :--- |
| [1](task1/) | [Main](task1/src/Main.java) | Parse the schedule, write a binary file, then read it back. |
| [2](task2/) | [MainHcl](task2/src/lab4hcl/MainHcl.java) | Decode the binary data and produce HCL. |
| [3](task3/) | [Maven descriptor](task3/pom.xml) | The descriptor declares TOMLJ. The example source is empty. |

Use the [task 1 notes](task1/README.txt) and [task 2 notes](task2/README.txt) from their own directories. Both programs resolve their input files relative to the working directory.

[Original report](report/Lab4_IKT.docx)

---

[← Lab 4](../Lab4/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 5 →](../Lab5/)
