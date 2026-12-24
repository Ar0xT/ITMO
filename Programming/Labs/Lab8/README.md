# Lab 8: music band manager with JavaFX

Lab 7 with a desktop interface. The bands are shown in a table and drawn on a canvas by their coordinates. The client asks the server for changes every three seconds, so edits from other users show up on their own.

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
