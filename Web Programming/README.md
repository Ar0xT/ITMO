<p align="center"><img src="../.github/art/web.svg" width="100%" alt="Web Programming · ITMO"></p>

One question runs through the course. Given a point and a radius, does the point land inside the shaded region? Both the shape and the code that answers the question change with each lab.

`JavaScript` &nbsp; `Canvas` &nbsp; `Java 17` &nbsp; `FastCGI` &nbsp; `Jakarta Servlet` &nbsp; `JSP`

## One point, three answers

Set `R = 2` and try `x = −0.5`, `y = −1`. In the middle plot, the point lies exactly on the line `y = −2x − R`. The comparison includes equality.

<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="../.github/art/regions.svg#still">
  <img src="../.github/art/regions.svg" width="100%" alt="The point (-0.5, -1) misses in Lab 1, hits the boundary in Lab 2 and misses in Lab 3.">
</picture>
</p>

| Lab | Where the check runs | Report |
| :--- | :--- | :--- |
| [01 · Browser](Lab1/) | JavaScript, Canvas and local storage | [PDF](Lab1/report.pdf) |
| [02 · HTTP](Lab2/) | Apache and a Java FastCGI process | [PDF](docs/report-lab2.pdf) |
| [03 · MVC](Lab3/) | Servlets and JSP on WildFly | [PDF](Lab3/docs/report.pdf) |
| [04 · Spring MVC](https://github.com/Ar0xT/web-lab-4) | Spring MVC and Thymeleaf | [Separate repository](https://github.com/Ar0xT/web-lab-4) |

[All reports](docs/) &nbsp; · &nbsp; The [Lab 3 deployment guide](Lab3/#running-it-on-helios) covers packaging, ports, WildFly and SSH forwarding.

---

[← Programming](../Programming/) &nbsp; · &nbsp; [Course index](../) &nbsp; · &nbsp; [Databases →](../Databases/)
