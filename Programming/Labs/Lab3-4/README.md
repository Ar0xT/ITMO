<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Programming](../../) &nbsp; / &nbsp; **Labs 3–4**

# Two journeys, one model

`Java 25` &nbsp; `Maven` &nbsp; `Variant 7876`

The story starts with a ship in a storm and switches to a cart on rough land. Both journeys share a model, but their failure conditions differ.

- Start with [Main](src/main/java/Main.java) and [Journey](src/main/java/Journey.java).
- Compare [SeaJourney](src/main/java/SeaJourney.java) with [LandJourney](src/main/java/LandJourney.java). Where does each check the environment?
- Follow [StormException](src/main/java/StormException.java) and [ExhaustedException](src/main/java/ExhaustedException.java) back to the code that handles them.

## Build and run

```sh
mvn package
java -cp target/classes Main
```

[Report and UML](lab3-4%20%D0%BE%D1%82%D1%87.docx) · [Project configuration](pom.xml)

---

[← Lab 2](../Lab2/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 5 →](../Lab5/)
