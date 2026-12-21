Task 1 | Round-trip a TOML schedule in Java
==========================================

Start in task1 with a JDK on your PATH. Use a copy of the directory if you
want to keep the archived binary intact. Main rewrites it on every run.

    javac -encoding UTF-8 -sourcepath src -d out src/Main.java
    java -cp out Main

Input    schedule_503266_v82.toml
Output   schedule_503266_v82.bin

Compare the parsed and restored schedules. The variant, day order and
individual events should agree. To inspect the format, open the writer and
reader in src/binary side by side. Task 2 consumes the binary file.
