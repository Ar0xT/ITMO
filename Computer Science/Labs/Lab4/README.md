<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Computer Science](../../) &nbsp; / &nbsp; **Lab 4**

# Serialize a weekly schedule

`Python 3` &nbsp; `struct` &nbsp; `TOML` &nbsp; `HCL` &nbsp; `XML` &nbsp; `Variant 82`

[Schedule](schedule_503266_v82.toml) · [Binary data](schedule_503266_v82.bin) · [HCL](schedule_503266_v82.hcl) · [XML](schedule_503266_v82.xml) · [Report](report/Lab4_IKT.docx)

## Reproduce the conversion

Run these in a working copy of the lab directory. The scripts use fixed filenames and overwrite the generated files.

```sh
python task1_required.py
python task2_additional1.py
python task4_additional3.py
```

The [reader and writer](task1_required.py) store byte lengths alongside variable-length text. Compare the restored Tuesday and Thursday classes with the [HCL serializer](task2_additional1.py) and [XML serializer](task4_additional3.py).

## Read the timing results

[Task 5](task5_additional4.py) repeats the conversion 100 times. The [pipeline timing](performance_results.txt) and the [parser comparison](performance_comparison.txt) measure different operations. Use the latter to compare parsers.

The [third script](task3_additional2.py) formats an Excel workbook. Its input belongs to [Lab 5](../Lab5/).

---

[← Lab 3](../Lab3.md) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 4 · Java →](../Lab4_Java_Attempt/)
