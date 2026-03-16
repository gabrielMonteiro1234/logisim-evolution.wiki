<img width="1024" height="372" alt="logisim-evolution-logo" src="https://github.com/user-attachments/assets/6d4079ef-261d-40fc-849b-980148b456e3" />

## What is Logisim-evolution?
Logisim-evolution is a free, open-source and cross-platform educational software tool for **designing and simulating digital logic circuits**.
It integrates tools, such as, electronic board integration (schematics can be simulated on real hardware), a chronograph for viewing signal evolution, VHDL/Verilog component specifications, TCL/TK console (interfaces between the circuit and the user).

<img width="200" height="177" alt="logisim-evolution-03-small" src="https://github.com/user-attachments/assets/0e5f183c-dc71-4cc9-b133-9e7dce23e791" />
<img width="200" height="177" alt="logisim-evolution-02-small" src="https://github.com/user-attachments/assets/bc8c54fc-109f-49a5-bde1-94b8aeda5344" />
<img width="200" height="177" alt="logisim-evolution-01-small" src="https://github.com/user-attachments/assets/74b0776e-5794-4499-ad85-f0b1bd054db3" />

## Technologies Involved
Logisim-evolution is written in **Java** and requires JDK/JRE 21 (or newer) to run, and uses **gradle** as a build system.
It uses **Java Swing/FlatLaf** for its UI.

## Origins and Objectives
It is a fork of Logisim, made by people from a group of Swiss institutes ([Haute École Spécialisée Bernoise](http://www.bfh.ch), [Haute École du paysage, d'ingénierie et d'architecture de Genève](http://hepia.hesge.ch), and [Haute École d'Ingénierie et de Gestion du Canton de Vaud](http://www.heig-vd.ch)) with improvements, new features (described above) and a modernized interface, in order to fit their courses.
The main objective of the project is to provide a powerful yet accessible logic circuit simulation environment from basic logic gates to advanced computer architecture for both hobbyist and students.

## Vitality and Community
Most development took place from December 2014 to March 2015, with a major refactor and substantial improvements made between July 2018 and March 2019. While primary development has since slowed, an active community and core contributors ensure the software continues to evolve with new translations, bug fixes, GUI enhancements, and added support for electronic boards.
In other words, we consider the project to be in its **maintenance/evolution phase**.

<img width="1200" height="864" alt="Code frequency" src="https://github.com/user-attachments/assets/8043bdc3-2266-4a44-9f88-a7aa32312767" />
<img width="1200" height="512" alt="Commits over time" src="https://github.com/user-attachments/assets/4c576c09-de27-469f-87ff-34b958901d1d" />

Currently, the repository has **203 open issues** (some dating back to 2022), 817 closed issues, 903 forks, 10 open pull requests, and 6.9k stars. To support new developers, the project **includes contributing guidelines and a collection of 'good first issues'**.
These range from **translation and documentation updates to bug fixes and feature improvements**.

## Importance and Value
It is an invaluable Open Educational Resource (OER) used by colleges and universities worldwide in computer science surveys, computer organization, and architecture courses.
By providing a cost-free, safe, and flexible alternative to physical hardware components, it allows students and hobbyists to design, simulate, and debug entire CPUs without the constraints of wiring a physical breadboard.

## Why We Consider It a Good Candidate To Contribute
Logisim-evolution is **welcoming for new contributors**, offering clear guidelines and a list of "good first issues". Although the project is in its maintenance phase, an active community ensures that your contributions are **promptly reviewed and valued**. With 6.9k stars and widespread educational use, our work will have a high impact.

## Coding Style
Logisim-evolution relies on a rigid coding style to maintain a clean, readable, and consistent codebase, especially given its large scale and large number of contributors. Because it is written in Java and uses Gradle as its build system, the project utilizes **Checkstyle** to enforce these rules. Checkstyle is a static analyzer tool that uses the **Google Java Style** code style.

Logisim-evolution contains a **checkstyle-suppressions.xml** config file located in project root directory, that contains the checks that are used in this project, including when a new commit is added to the repository.

To ensure these coding standards are met during development, contributors have several convenient options for running Checkstyle. Contributors can install and configure the **[CheckStyle-IDEA plugin](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea)** (by Jamie Shiell) in IntelliJ to view style feedback directly within the IDE. Alternatively, the checks are integrated into the project's Gradle build system and can be run from the command line using **./gradlew checkstyleMain**. Finally, to prevent formatting issues from slipping into the repository altogether, contributors are highly encouraged to install the provided **pre-commit hooks**, which will automatically check the code and block commits that fail to pass the style tests.

## Community Creations
Because Logisim-evolution bridges the gap between software simulation and physical hardware, it has cultivated a community that loves pushing the tool to its limits. Enthusiasts and students frequently share impressive, highly complex projects across different platforms.

Some standout examples of what the community has built include:
* **Advanced Networking:** Pushing the boundaries of an educational simulator, users have successfully designed a [simple static web server](https://github.com/logisim-evolution/logisim-evolution/discussions/2218) by cleverly leveraging Logisim-evolution's Telnet component to handle HTTP requests.
* **Hardware-Level Games:** Users have built fully playable classic games implemented entirely in logic gates, such as this [complete Pong game with a working score system](https://github.com/logisim-evolution/logisim-evolution/discussions/2219), utilizing the software's LED matrix, counters, and display components.
* **Practical Devices:** Users also build specific hardware tools like this [functional 8-bit calculator](https://www.youtube.com/watch?v=95EB_owpQDA) designed from scratch with its own math data path and 7-segment display logic.