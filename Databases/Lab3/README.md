<img src="../../.github/art/north.svg" width="18" alt=""> [ITMO](../../) &nbsp; / &nbsp; [Databases](../) &nbsp; / &nbsp; **Lab 3**

# Which actions should the database reject?

`PostgreSQL` &nbsp; `PL/pgSQL` &nbsp; `3NF` &nbsp; `BCNF`

The [normalization report](%D0%9B%D0%B0%D0%B13.docx) starts with functional dependencies and considers where duplicated data might save a join. The [trigger](trigger.sql) enforces a rule when a person starts a new action.

## Before inserting into `PersonAction`

`check_person_hypnotic_state` reads the most recent state by descending ID. The trigger function uses the result to choose a branch.

| Most recent state | Trigger behavior |
| :--- | :--- |
| Hypnotic | Raises an exception before the action can be inserted. |
| Other state or no history | Attempts to append a normal state and returns the pending action. |

The trigger expects the domain tables to exist. Check the [original schema notes](../Lab1/mini-manual.txt) before testing multiple states for one person.

---

[← Lab 2](../Lab2/) &nbsp; · &nbsp; [Course index](../) &nbsp; · &nbsp; [Lab 4 →](../Lab4/)
