<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset=".github/art/neva.svg#still">
  <img src=".github/art/neva.svg" width="100%" alt="ITMO University · Software Engineering · Ar0xT’s course archive in Saint Petersburg">
</picture>
</p>

<p align="center">
  <strong>Tserendorj Ariunbat</strong> &emsp; System&nbsp;and&nbsp;Application&nbsp;Software
</p>

<p align="center">
  <a href="Programming/Labs/Lab8/"><picture><source media="(prefers-reduced-motion: reduce)" srcset=".github/art/bands.svg#still"><img src=".github/art/bands.svg" width="32%" alt="Band Manager · JavaFX client and PostgreSQL server"></picture></a> <a href="Web%20Programming/"><picture><source media="(prefers-reduced-motion: reduce)" srcset=".github/art/points.svg#still"><img src=".github/art/points.svg" width="32%" alt="Point in Area · compare the web labs"></picture></a> <a href="Computer%20architecture/scheme/"><picture><source media="(prefers-reduced-motion: reduce)" srcset=".github/art/silicon.svg#still"><img src=".github/art/silicon.svg" width="32%" alt="M68K · animated instruction trace"></picture></a>
</p>

## Find a course

Choose a course or jump straight to a lab. All guides are in English. Most reports are in Russian.

| Course | Quick links | Stack and topics |
| :--- | :--- | :--- |
| [**Programming**](Programming/) | [1](Programming/Labs/Lab1/) · [2](Programming/Labs/Lab2/) · [3-4](Programming/Labs/Lab3-4/) · [5](Programming/Labs/Lab5/) · [6](Programming/Labs/Lab6/) · [7](Programming/Labs/Lab7/) · [8](Programming/Labs/Lab8/) | Java, Maven, TCP, PostgreSQL, JavaFX |
| [**Web Programming**](Web%20Programming/) | [1](Web%20Programming/Lab1/) · [2](Web%20Programming/Lab2/) · [3](Web%20Programming/Lab3/) · [4↗](https://github.com/Ar0xT/web-lab-4) | JavaScript, FastCGI, JSP, Spring MVC |
| [**Databases**](Databases/) | [1](Databases/Lab1/) · [2](Databases/Lab2/) · [3](Databases/Lab3/) · [4](Databases/Lab4/) | PostgreSQL, SQL, PL/pgSQL |
| [**Computer Architecture**](Computer%20architecture/) | [M68K trace](Computer%20architecture/scheme/) | Microcode, register transfers, draw.io |
| [**Professional Activity**](Fundamentals%20of%20Professional%20Activity/) | [1](Fundamentals%20of%20Professional%20Activity/Labs/Lab1/) · [2](Fundamentals%20of%20Professional%20Activity/Labs/Lab2/) · [3](Fundamentals%20of%20Professional%20Activity/Labs/Lab3/) · [4](Fundamentals%20of%20Professional%20Activity/Labs/Lab4/) · [5](Fundamentals%20of%20Professional%20Activity/Labs/Lab5/) · [6](Fundamentals%20of%20Professional%20Activity/Labs/Lab6/) · [7](Fundamentals%20of%20Professional%20Activity/Labs/Lab7/) | Unix, BCOMP, assembly, device I/O |
| [**Computer Science**](Computer%20Science/) | [1](Computer%20Science/Labs/Lab1/) · [2](Computer%20Science/Labs/Lab2/) · [3](Computer%20Science/Labs/Lab3.md) · [4](Computer%20Science/Labs/Lab4/) · [5](Computer%20Science/Labs/Lab5/) · [6](Computer%20Science/Labs/Lab6/) | Python, Java, TOML, XML, Excel, LaTeX |
| [**Physics**](Physics/) | [1.02](Physics/Lab1.02/) · [1.03](Physics/Lab1.03/) · [1.05](Physics/Lab1.05/) | Acceleration, collisions, damping |
| [**History**](History/) | [Essays](History/Essays/) · [Projects](History/Assignments/) | Museums, art and newspapers |
| [**Life Safety**](Life%20Safety/) | [Case studies](Life%20Safety/) | Personal planning, fraud awareness |
| [**Teamwork**](Team%20work%20and%20communication/) | [Guide](Team%20work%20and%20communication/) | Team roles, feedback, negotiation |

<details>
<summary><strong>Three ways through the archive</strong></summary>

### Build one application four times

Start with [an XML file](Programming/Labs/Lab5/), follow a [TCP packet](Programming/Labs/Lab6/), check [who owns a record](Programming/Labs/Lab7/) and watch [two desktop clients synchronize](Programming/Labs/Lab8/).

### Test the same point three times

Keep the radius at 2 and the point at (−0.5, −1). [Compare the three regions](Web%20Programming/) and find the one boundary that counts as a hit.

### Follow an addition down to the hardware

Compare the memory write in [MADD](Fundamentals%20of%20Professional%20Activity/Labs/Lab7/) with the [M68K register write](Computer%20architecture/scheme/). In which tick does the destination change?

</details>

<details>
<summary><strong>Download a single lab</strong></summary>

Use a sparse checkout to work with one directory. For example, to get the desktop client and its matching server, run the following in a terminal.

```sh
git clone --filter=blob:none --sparse https://github.com/Ar0xT/ITMO.git
cd ITMO
git sparse-checkout set "Programming/Labs/Lab8"
```

Use `git sparse-checkout add "Web Programming/Lab3"` to bring in another project later.

</details>

## Using this work

Try your own variant first. Compare the input and intermediate steps before looking at the result. Cite any material you use and follow your course’s academic integrity rules.

My original material is licensed under [CC BY-NC-SA 4.0](LICENSE). Credit the author, link the [license terms](https://creativecommons.org/licenses/by-nc-sa/4.0/), identify changes and share adaptations under the same license for noncommercial use. Third-party materials and linked projects retain their own terms.

<p align="center">
  <img src=".github/art/north.svg" width="26" alt=""><br>
  <a href="https://github.com/Ar0xT">Ar0xT</a> &nbsp; · &nbsp; <a href="LICENSE">CC BY-NC-SA 4.0</a>
</p>
