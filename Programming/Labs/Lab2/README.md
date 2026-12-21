<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Programming](../../) &nbsp; / &nbsp; **Lab 2**

# A six-member battle

`Java` &nbsp; `ITMO battle library` &nbsp; `Variant 465673`

[Main.java](src/main/Main.java) puts three fighters on each side and starts a battle. The interesting part is how little the launcher knows about the moves.

| Layer | Where to read |
| :--- | :--- |
| Team composition | [Battle setup](src/main/Main.java) |
| Inherited stats and moves | [Normal types](src/pokemon/normal/) · [Water types](src/pokemon/water/) |
| Effects | [Physical](src/moves/physical/) · [Special](src/moves/special/) · [Status](src/moves/status/) |
| Class relationships | [Report and UML](report/lab2%20%D0%BE%D1%82%D1%87.docx) |

## Run from this directory

```sh
javac -encoding UTF-8 -cp lib/Pokemon.jar -d out -sourcepath src src/main/Main.java
java -cp "out:lib/Pokemon.jar" main.Main
```

On Windows use `"out;lib/Pokemon.jar"` for the runtime classpath. The [course library](lib/Pokemon.jar) is already present.

---

[← Lab 1](../Lab1/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Labs 3–4 →](../Lab3-4/)
