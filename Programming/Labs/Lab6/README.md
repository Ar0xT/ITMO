# Lab 6: music band manager over TCP

Lab 5 split into a console client and a server that keeps the collection. The `common` module has the classes both of them use.

**The client in this folder doesn't compile.** `CommandDispatcher` imports four classes that aren't in the repo. For a client and server that work together, use [Lab 7](../Lab7/).

The server still builds. You need JDK 17 and Maven.

```sh
mvn -pl server -am package
cp bands.xml my-bands.xml
MUSIC_BAND_DATA=my-bands.xml java -jar server/target/server-1.0-SNAPSHOT.jar 5000
```

In PowerShell, set the variable the way [Lab 5](../Lab5/) does.
