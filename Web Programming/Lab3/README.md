<img src="../../.github/art/north.svg" width="18" alt=""> [ITMO](../../) &nbsp; / &nbsp; [Web Programming](../) &nbsp; / &nbsp; **Lab 3 · 777**

# Point in area with servlets and JSP

`Java 17` &nbsp; `Jakarta EE 10` &nbsp; `WildFly 27+` &nbsp; `Maven` &nbsp; `MVC`

Tserendorj Ariunbat · P3213 · Autumn 2026 &nbsp; / &nbsp; [PDF report](docs/report.pdf) · [Word report](docs/report.docx)

Choose a radius and click the graph, or enter a point in the form. The application stores each result in the HTTP session. The table and graph share that history until you clear it.

<p align="center"><img src="docs/images/area.png" width="384" alt="Variant 777 with a square in the upper right, a triangle in the upper left and a quarter circle below the square"></p>

## Variant 777

| Input | Control | Accepted values |
| :--- | :--- | :--- |
| X | Text | Strictly between −3 and 3 |
| Y | Select | −2 to 2 in steps of 0.5 |
| R | Checkbox | 1 to 3 in steps of 0.5 |

## Follow one GET request

1. [ControllerServlet](src/main/java/lab3/controllers/ControllerServlet.java) routes the request to the form or forwards it to the checker.
2. [AreaCheckServlet](src/main/java/lab3/controllers/AreaCheckServlet.java) validates the input, calls [AreaChecker](src/main/java/lab3/models/AreaChecker.java) and saves a [Result](src/main/java/lab3/models/Result.java).
3. [index.jsp](src/main/webapp/WEB-INF/index.jsp) renders the form and history. [result.jsp](src/main/webapp/WEB-INF/result.jsp) shows the outcome.

The JSPs live under `WEB-INF`. The checker expects a forward from the controller. Start at `/lab3/` for the full flow.

[Browser code](src/main/webapp/script.js) · [Styles](src/main/webapp/styles.css) · [Remotion backgrounds](src/main/webapp/media/)

The hit, miss and error pages have different background videos. Reduced-motion mode uses still images.

## Running it on Helios

### What you need

- **JDK 17** or newer, both on your machine and on Helios (use `java -version` to check)
- [**Maven**](https://maven.apache.org/download.cgi)
- [**WildFly**](https://www.wildfly.org/downloads/) 27 or newer, since the code uses the `jakarta` packages
- your **Helios login** and the **portbase** you were given

In the commands below, swap these for your own values

| Placeholder | Meaning |
|---|---|
| `sXXXXXX` | your Helios login |
| `PORTBASE` | the assigned HTTP port, for example 24000 |
| `wildfly-XX` | the WildFly folder name, it depends on the version you downloaded |

### 1. Build the WAR

```bash
mvn clean package
```

That gives you `target/lab3.war`. The name comes from `finalName` in the pom, and it also becomes the address, so the app ends up at `/lab3/`.

See the [build configuration](pom.xml) for the WAR name and the server-provided Servlet API.

### 2. Put WildFly on Helios

Grab the `.tar.gz` from [wildfly.org/downloads](https://www.wildfly.org/downloads/), copy it over and unpack it there.

```bash
scp -P 2222 wildfly-XX.tar.gz sXXXXXX@se.ifmo.ru:~/
ssh -p 2222 sXXXXXX@se.ifmo.ru
tar -xzf wildfly-XX.tar.gz
```

### 3. Move WildFly to your ports

Helios is shared by all of our university peers, so the default ports are almost surely taken. Open `~/wildfly-XX/standalone/configuration/standalone.xml`, scroll down to `<socket-binding-group>` and give every binding a port from your range.

### 4. Start it in standalone mode

```bash
cd ~/wildfly-XX/bin
nohup ./standalone.sh -b 0.0.0.0 > ~/wildfly.log 2>&1 &
```

| Piece | Why it's there |
|---|---|
| `standalone.sh` | the standalone mode the lab asks for |
| `-b 0.0.0.0` | opens the http listener to every IP, which the lab also asks for |
| `nohup` and `&` | WildFly keeps running after you log out |
| `> ~/wildfly.log` | everything WildFly prints goes into that file |

Then watch the log until a line with `started in` shows up.

```bash
tail -f ~/wildfly.log
```

### 5. Deploy the WAR

From your own machine

```bash
scp -P 2222 target/lab3.war sXXXXXX@se.ifmo.ru:~/
```

Then on Helios

```bash
cp ~/lab3.war ~/wildfly-XX/standalone/deployments/
ls ~/wildfly-XX/standalone/deployments/
```

To update the app later, just copy a new war over the old one and WildFly redeploys it by itself.

### 6. Open it

The easiest way to reach it from home is an SSH tunnel. Leave this running in its own terminal

```bash
ssh -p 2222 -L 9000:localhost:PORTBASE sXXXXXX@se.ifmo.ru
```

and open **http://localhost:9000/lab3/** in your browser. Port 9000 can be replaced by any free port you pick.

## References

[Jakarta Servlet 6.0](https://jakarta.ee/specifications/servlet/6.0/) · [Jakarta Pages 3.1](https://jakarta.ee/specifications/pages/3.1/) · [WildFly documentation](https://docs.wildfly.org/) · [Remotion](https://www.remotion.dev/)

---

[← Lab 2](../Lab2/) · [Web Programming](../) · [Lab 4 on GitHub →](https://github.com/Ar0xT/web-lab-4)
