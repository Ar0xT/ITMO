Task 2 | Turn the binary schedule into HCL
=========================================

Start in task2. This directory already contains a binary schedule. To try
your own Task 1 output, place a copy here under the same name.

    javac -encoding UTF-8 -sourcepath src -d out src/lab4hcl/MainHcl.java
    java -cp out lab4hcl.MainHcl

Input    schedule_503266_v82.bin
Output   schedule_503266_v82.hcl

The program replaces the output file and prints a preview. Compare one
event with the original TOML. For the nesting rules, read
src/lab4hcl/serializer/HclSerializer.java.
