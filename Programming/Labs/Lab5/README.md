# Lab 5: music band manager

A console app for a collection of music bands. The bands stay in memory while it runs, and `save` writes them to an XML file. It can also run commands from a script file with `execute_script`.

You need JDK 17 and Maven. The app takes its file path from `MUSIC_BAND_DATA`. Use a copy of `bands.xml`, because `save` overwrites the file.

```sh
mvn package
cp bands.xml my-bands.xml
MUSIC_BAND_DATA=my-bands.xml java -jar target/Lab5-1.0-SNAPSHOT.jar
```

In PowerShell:

```powershell
mvn package
Copy-Item bands.xml my-bands.xml
$env:MUSIC_BAND_DATA = "my-bands.xml"
java -jar target/Lab5-1.0-SNAPSHOT.jar
```

Type `help` to see the commands.
