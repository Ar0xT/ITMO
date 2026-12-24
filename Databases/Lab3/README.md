# Lab 3: normal forms and a trigger

The [report](%D0%9B%D0%B0%D0%B13.docx) goes through functional dependencies, 3NF and BCNF for the tables from [Lab 1](../Lab1/).

[trigger.sql](trigger.sql) runs before a new action is added. If the person is hypnotized, it blocks the action. Otherwise it saves a `normal` state for them.
