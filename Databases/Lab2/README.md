<img src="../../.github/art/north.svg" width="18" alt=""> [ITMO](../../) &nbsp; / &nbsp; [Databases](../) &nbsp; / &nbsp; **Lab 2**

# Seven questions about student records

`PostgreSQL` &nbsp; `SQL` &nbsp; `Aggregates`

The queries use the university teaching database. The six tables from Lab 1 describe a different domain. Keep the original identifiers when running these files.

| Query | What to inspect |
| :--- | :--- |
| [01](queries/querie1.sql) | Join record types to records and compare the two upper bounds on the ID. |
| [02](queries/querie2.sql) | Check what survives two right joins and a date filter. |
| [03](queries/querie3.sql) | Detect a missing middle name stored as null, an empty string or whitespace. |
| [04](queries/querie4.sql) | Count first names after filtering study plans by attendance mode. |
| [05](queries/querie5.sql) | Compare each group’s average age with the average in group 3100. |
| [06](queries/querie6.sql) | Use the diagnostic count to check the one-day enrollment window. |
| [07](queries/querie7.sql) | Find students who share a first name across different birth dates. |

[Assignment and results](report.docx) · [Query directory](queries/)

---

[← Lab 1](../Lab1/) &nbsp; · &nbsp; [Course index](../) &nbsp; · &nbsp; [Lab 3 →](../Lab3/)
