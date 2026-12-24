# Lab 7: music band manager with PostgreSQL

Lab 6 with user accounts and a PostgreSQL database instead of an XML file. The server handles several clients at once, and users can only change the bands they added.

You need JDK 25, Maven and PostgreSQL.

1. Create an empty database and run [schema.sql](schema.sql) on it.
2. Set `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` and `DB_PASSWORD` for the server.
3. Build everything and start the server:

   ```sh
   mvn package
   java -jar server/target/server-1.0-SNAPSHOT-shaded.jar 5000
   ```

4. Start the client in another terminal:

   ```sh
   java -jar client/target/client-1.0-SNAPSHOT.jar localhost 5000
   ```
