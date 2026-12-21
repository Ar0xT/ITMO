<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Computer Science](../../) &nbsp; / &nbsp; **Lab 5**

# Inspect a workbook from the terminal

`Excel` &nbsp; `Python` &nbsp; `openpyxl` &nbsp; `tabulate`

[Original workbook](Lab5.xlsx) · [Direct formatting](Lab5_Formatted_Direct.xlsx) · [Bordered copy](Lab5_With_Borders.xlsx)

The worksheet uses integer arithmetic to display individual bits. The [Python script](Lab5_dop.py) prints rows 1–15 and columns A–Z, skipping column F.

## Print the table

```sh
python -m pip install openpyxl tabulate
python Lab5_dop.py
```

The script reads cached results with `data_only=True`. If a formula looks blank, recalculate and save a copy of the workbook in a spreadsheet application before reading it.

The [border formatting script](../Lab4/task3_additional2.py) is stored in the adjacent lab. It expects `Lab5.xlsx` in its working directory.

---

[← Lab 4 · Java](../Lab4_Java_Attempt/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 6 →](../Lab6/)
