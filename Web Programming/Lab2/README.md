# Lab 2: point check with FastCGI

The page sends the point to a Java FastCGI program running behind Apache and gets the result back as JSON.

- `lab2-frontend`: the page
- `lab2-backend`: the Java program
- `fcgi`: the FastCGI library classes
- `httpd.conf`: the Apache config

To build the backend, you need JDK 17 and Maven. If Maven can't find `fastcgi-lib`, install it from the `fcgi` folder first:

```sh
jar --create --file fastcgi-lib.jar -C fcgi com
mvn install:install-file -Dfile=fastcgi-lib.jar -DgroupId=com.fastcgi -DartifactId=fastcgi-lib -Dversion=1.0 -Dpackaging=jar
```

Then build it:

```sh
mvn -f lab2-backend/pom.xml package
```

This creates `lab2-backend/target/server.jar`. Change the paths and the port in `httpd.conf` to match your setup.

Report: [PDF](../docs/report-lab2.pdf), [Word](../docs/report.docx)
