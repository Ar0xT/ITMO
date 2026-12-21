<img src="../../../.github/art/north.svg" width="18" alt=""> [ITMO](../../../) &nbsp; / &nbsp; [Programming](../../) &nbsp; / &nbsp; **Lab 6**

# Music Band Manager · TCP

`Java 17` &nbsp; `Maven` &nbsp; `Java NIO` &nbsp; `TCP` &nbsp; `XML`

The collection moves to a server. A console client now sends a request and receives a result over a socket. Both sides depend on [common](common/).

## Follow one packet

1. [ClientMain](client/src/main/java/client/ClientMain.java) sets up the console and connection.
2. [PacketCodec](common/src/main/java/common/network/PacketCodec.java) converts messages to bytes. [FramedTcpIO](common/src/main/java/common/network/tcp/FramedTcpIO.java) writes the payload length first so a reader can recover one message at a time.
3. [ServerMain](server/src/main/java/server/ServerMain.java) handles socket readiness. [CommandProcessor](server/src/main/java/server/CommandProcessor.java) selects the operation.

## Build the server

```sh
mvn -pl server -am package
```

Set `MUSIC_BAND_DATA` to the path of a working copy of [bands.xml](bands.xml). The server accepts an optional port and defaults to `5000`.

```sh
java -jar server/target/server-1.0-SNAPSHOT.jar 5000
```

> [!NOTE]
> The archived client does not compile. [CommandDispatcher](client/src/main/java/client/commands/CommandDispatcher.java) imports four handler classes absent from [the handlers directory](client/src/main/java/client/commands/handlers/). To run a complete client and server, use [Lab 7](../Lab7/) as a pair.

---

[← Lab 5](../Lab5/) &nbsp; · &nbsp; [Course index](../../) &nbsp; · &nbsp; [Lab 7 →](../Lab7/)
