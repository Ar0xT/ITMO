<img src="../../.github/art/north.svg" width="18" alt=""> [ITMO](../../) &nbsp; / &nbsp; [Databases](../) &nbsp; / &nbsp; **Lab 1**

# Model a scene in six tables

`PostgreSQL` &nbsp; `DDL` &nbsp; `Foreign keys` &nbsp; `Enums`

A person can perform an action, interact with an object and have a history of states. The [report](report.docx) develops the model. The [SQL notes](mini-manual.txt) contain the types, tables and example records.

## Read the relationships

```text
Person ─── PersonAction ─── ActionType
   ├────── ObjectInteraction ─── Object
   └────── State
```

Read the two references in `State` carefully. Both `id` and `person_id` point to `Person(id)` in this snapshot. The sample has two people and three states, so a fresh database can reject the third state. Keep that distinction in mind when reading [Lab 3](../Lab3/).

---

[Course index](../) &nbsp; · &nbsp; [Lab 2 →](../Lab2/)
