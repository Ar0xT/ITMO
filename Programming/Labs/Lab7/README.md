<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Programming](../../) &nbsp; / &nbsp; **Lab 7**

# Music Band Manager · PostgreSQL

`Java 25` &nbsp; `PostgreSQL` &nbsp; `JDBC` &nbsp; `TCP` &nbsp; `Maven`

A change now has two questions to answer. Who owns this band, and what happens if the database rejects the write?

## Follow a change

| Boundary | Code |
| :--- | :--- |
| Sign-in and command entry | [Console application](client/src/main/java/client/app/ClientApplication.java) · [credentials](common/src/main/java/common/network/AuthCredentials.java) |
| Authentication | [AuthService](server/src/main/java/server/utilities/AuthService.java) |
| Command processing | [ServerApplication](server/src/main/java/server/app/ServerApplication.java) · [Update](server/src/main/java/server/commands/impl/Update.java) |
| Persistence | [CollectionManager](server/src/main/java/server/utilities/CollectionManager.java) · [PostgresBandRepository](server/src/main/java/server/utilities/db/repository/PostgresBandRepository.java) |

Compare an update from the owner with one from another account. Follow the return value from the repository back to the console.

### Run locally

Use JDK 25 and Maven from the lab root. Create an empty PostgreSQL database for this lab, then apply [schema.sql](schema.sql) to it once. The server reads `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` and `DB_PASSWORD` from its environment. Set them for that database before launch.

```sh
mvn package
java -jar server/target/server-1.0-SNAPSHOT-shaded.jar 5000
```

Start the console client in a second terminal from the same directory.

```sh
java -jar client/target/client-1.0-SNAPSHOT.jar localhost 5000
```

The server JAR with `-shaded` in its name bundles the JDBC driver. The [database configuration](server/src/main/java/server/utilities/db/DbConfig.java) and the [schema](schema.sql) are the first places to check if startup fails.

---

[← Lab 6](../Lab6/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 8 →](../Lab8/)
