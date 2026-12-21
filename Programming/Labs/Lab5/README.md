<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Programming](../../) &nbsp; / &nbsp; **Lab 5**

# Music Band Manager · XML

`Java 17` &nbsp; `Maven` &nbsp; `XML` &nbsp; `CLI`

The first version keeps the band collection in one process. A console command changes memory, and `save` writes the collection back to XML.

## Try it on a copy

From this directory, in a POSIX shell, copy the sample so a save cannot overwrite the original.

```sh
mvn package
export MUSIC_BAND_DATA="$(mktemp)"
cp bands.xml "$MUSIC_BAND_DATA"
java -jar target/Lab5-1.0-SNAPSHOT.jar
```

In PowerShell, use `$env:MUSIC_BAND_DATA = (New-TemporaryFile).FullName` followed by `Copy-Item bands.xml $env:MUSIC_BAND_DATA` before launching the JAR.

Try `help`, `info` and `show` first. Then compare [the XML](bands.xml) with [MusicBand](src/main/java/models/MusicBand.java).

## Follow a command

[Main](src/main/java/Main.java) → [Console](src/main/java/console/Console.java) → [CommandManager](src/main/java/utilities/CommandManager.java) → [commands](src/main/java/commands/)

[FileManager](src/main/java/utilities/FileManager.java) handles persistence. [ExecuteScript](src/main/java/commands/ExecuteScript.java) shows how the same commands can come from a file.

---

[← Labs 3–4](../Lab3-4/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 6 →](../Lab6/)
