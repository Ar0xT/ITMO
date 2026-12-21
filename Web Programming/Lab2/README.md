<img src="../../.github/art/north.svg" width="18" alt=""> [ITMO](../../) &nbsp; / &nbsp; [Web Programming](../) &nbsp; / &nbsp; **Lab 2 · 228**

# From a form to a FastCGI process

`Java 17` &nbsp; `BigDecimal` &nbsp; `FastCGI` &nbsp; `Apache HTTP Server` &nbsp; `Fetch API`

The [frontend](lab2-frontend/script.js) sends a GET request to `/fcgi-bin/server.jar`. Apache forwards it to the Java process. The response comes back as JSON.

## Trace a boundary hit

Use `?x=-0.5&y=-1&r=2`. The sloped edge of the triangle is `y = −2x − R`, so the point should be accepted.

1. [QueryParser](lab2-backend/src/main/java/ru/ifmo/se/lab2/QueryParser.java) extracts query parameters.
2. [Validator](lab2-backend/src/main/java/ru/ifmo/se/lab2/Validator.java) checks the allowed X and R values and the open interval `−3 < y < 3`.
3. [AreaChecker](lab2-backend/src/main/java/ru/ifmo/se/lab2/AreaChecker.java) uses decimal comparisons. [Json](lab2-backend/src/main/java/ru/ifmo/se/lab2/Json.java) prepares the response.

## Build the backend

The [POM](lab2-backend/pom.xml) expects `com.fastcgi:fastcgi-lib:1.0`. If Maven cannot resolve it, package the supplied [FastCGI classes](fcgi/com/fastcgi/) and install the JAR in your local Maven repository from this directory.

```sh
jar --create --file fastcgi-lib.jar -C fcgi com
mvn install:install-file -Dfile=fastcgi-lib.jar -DgroupId=com.fastcgi -DartifactId=fastcgi-lib -Dversion=1.0 -Dpackaging=jar
```

Run `mvn -f lab2-backend/pom.xml package` to produce `lab2-backend/target/server.jar`. Match the paths and listener port in [httpd.conf](httpd.conf) to your own environment. The frontend needs the HTTP route above.

[PDF report](../docs/report-lab2.pdf) · [Word report](../docs/report.docx)

---

[← Lab 1](../Lab1/) · [Web Programming](../) · [Lab 3 →](../Lab3/)
