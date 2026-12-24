# Lab 4: timetable in different formats

Variant 82.

Python scripts that read a class timetable from TOML and convert it to a binary file, HCL and XML. The main task parses the TOML by hand.

| Script | What it does |
| --- | --- |
| [task1_required.py](task1_required.py) | TOML to binary and back |
| [task2_additional1.py](task2_additional1.py) | Writes HCL |
| [task3_additional2.py](task3_additional2.py) | Formats the Excel file from [Lab 5](../Lab5/) |
| [task4_additional3.py](task4_additional3.py) | Writes XML |
| [task5_additional4.py](task5_additional4.py) | Times 100 runs |

Run them from this folder, for example `python task1_required.py`. They overwrite the files they generate.

`task3_additional2.py` needs the `openpyxl` package and a copy of `Lab5.xlsx` in this folder.

In the timing test, a library parser was 5.6 times faster than the hand-written one ([results](performance_comparison.txt)).

[Report](report/Lab4_IKT.docx)
