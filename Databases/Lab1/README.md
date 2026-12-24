# Lab 1: table design

Six tables for people, objects, actions and states. The [report](report.docx) explains the model, and [mini-manual.txt](mini-manual.txt) has the SQL with some notes.

Known bug: `State.id` is also a foreign key to `Person`. The sample data has two people and three states, so the `INSERT` for the states fails.
