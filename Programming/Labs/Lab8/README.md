<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Programming](../../) &nbsp; / &nbsp; **Lab 8**

# Music Band Manager · Desktop

`Java 25` &nbsp; `JavaFX 21.0.6` &nbsp; `FXML` &nbsp; `PostgreSQL` &nbsp; `TCP`

The same bands appear as rows in a table and as marks on a canvas. Open two clients, edit a band in one and watch the other refresh.

## How the views stay in sync

[SyncService](client/src/main/java/client/javafx/sync/SyncService.java) polls every three seconds. Compare the change tracking in [AppState](client/src/main/java/client/ui/AppState.java) with the rendering in [BandTableView](client/src/main/java/client/javafx/components/BandTableView.java) and [VisualizationCanvas](client/src/main/java/client/javafx/components/VisualizationCanvas.java).

[Client guide](client/) · [Shared protocol](common/src/main/java/common/network/) · [Server](server/src/main/java/server/app/) · [Database schema](schema.sql)

### Run locally

Use JDK 25 and Maven from the lab root. Create an empty PostgreSQL database for this lab, then apply [schema.sql](schema.sql) to it once. The server reads `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` and `DB_PASSWORD` from its environment. Set them for that database before launch.

```sh
mvn package
java -jar server/target/server-1.0-SNAPSHOT-shaded.jar 5000
```

Start the desktop client in a second terminal from the same directory.

```sh
java -jar client/target/client-1.0-SNAPSHOT.jar localhost 5000
```

The server JAR with `-shaded` in its name bundles the JDBC driver. The [database configuration](server/src/main/java/server/utilities/db/DbConfig.java) and the [schema](schema.sql) are the first places to check if startup fails.

---

[← Lab 7](../Lab7/) &nbsp; · &nbsp; [Course index](../../)
