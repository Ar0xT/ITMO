# Lab 3: point check with servlets and JSP

Variant 777.

You pick X, Y and R in a form, or click the graph, and the server checks whether the point is inside the area. The results are kept in the HTTP session, so the table and the graph show your earlier checks until you clear them.

<img src="docs/images/area.png" width="384" alt="The area for variant 777: a square, a triangle and a quarter circle">

| Input | Control | Allowed values |
| --- | --- | --- |
| X | text field | between −3 and 3, not including −3 and 3 |
| Y | select | −2 to 2 in steps of 0.5 |
| R | checkbox | 1 to 3 in steps of 0.5 |

`ControllerServlet` gets every request. It shows the form, clears the results, or forwards a point to `AreaCheckServlet`, which validates it, checks it and saves the result. The pages are `index.jsp` and `result.jsp`.

The background videos were made with [Remotion](https://www.remotion.dev/).

Report: [PDF](docs/report.pdf), [Word](docs/report.docx)

## Running it on Helios

You need JDK 17 or newer, Maven, [WildFly](https://www.wildfly.org/downloads/) 27 or newer, and your Helios login and portbase.

In the commands below, change these to your own:

- `sXXXXXX`: your Helios login
- `PORTBASE`: your HTTP port, for example 24000
- `wildfly-XX`: the name of your WildFly folder

1. Build the app. This creates `target/lab3.war`.

   ```sh
   mvn clean package
   ```

2. Copy WildFly to Helios and unpack it.

   ```sh
   scp -P 2222 wildfly-XX.tar.gz sXXXXXX@se.ifmo.ru:~/
   ssh -p 2222 sXXXXXX@se.ifmo.ru
   tar -xzf wildfly-XX.tar.gz
   ```

3. Open `~/wildfly-XX/standalone/configuration/standalone.xml`, find `<socket-binding-group>` and change the ports to ones from your range. Everyone shares the server, so the default ports are usually taken.

4. Start WildFly. With `nohup` and `&` it keeps running after you log out.

   ```sh
   cd ~/wildfly-XX/bin
   nohup ./standalone.sh -b 0.0.0.0 > ~/wildfly.log 2>&1 &
   tail -f ~/wildfly.log
   ```

   Wait for `started in` in the log, then press Ctrl+C.

5. Copy the app from your own computer:

   ```sh
   scp -P 2222 target/lab3.war sXXXXXX@se.ifmo.ru:~/
   ```

   Then deploy it on Helios:

   ```sh
   cp ~/lab3.war ~/wildfly-XX/standalone/deployments/
   ```

   To update the app later, copy the new file over the old one.

6. Open a tunnel from your own computer and leave it running:

   ```sh
   ssh -p 2222 -L 9000:localhost:PORTBASE sXXXXXX@se.ifmo.ru
   ```

   The app is now at `http://localhost:9000/lab3/`.
