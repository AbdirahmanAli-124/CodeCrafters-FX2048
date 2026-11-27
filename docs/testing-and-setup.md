
# Testing and Setup Guide

## 1. Project Overview

2048FX is a desktop version of the 2048 puzzle game developed using JavaFX 26.0.1 and Java 25.

This document explains the software requirements, project setup, build process, execution steps, and basic testing procedures.

## 2. Prerequisites

Before building and running the application, install:

- OpenJDK 25
- Maven Wrapper (included in the project; no separate Maven installation is required)
- JavaFX 26.0.1 (dependencies are managed through Maven)
- Visual Studio Code or another Java-compatible IDE (optional)

Make sure Java 25 is installed and that the `JAVA_HOME` environment variable points to the correct JDK installation.

To check the Java version, run:

```bash
java -version
```

## 3. Project Setup

1. Clone the project repository:

```bash
git clone https://github.com/AbdirahmanAli-124/CodeCrafters-FX2048.git
```

2. Open the project folder in Visual Studio Code or a terminal.

3. Navigate to the project root directory, where `pom.xml` and `mvnw` are located.

4. On macOS or Linux, if the Maven Wrapper is not executable, run:

```bash
chmod +x mvnw
```

## 4. Building the Project

The project uses Maven for building.

To build the project, run:

```bash
./mvnw clean package
```

The Maven Wrapper downloads and uses the required Maven version.

## 5. Running the Application

To launch the 2048FX desktop application, run:

```bash
./mvnw javafx:run
```

The application should open in a desktop window.

## 6. Testing Procedures

The following manual checks can be used to verify the main game functionality.

| Test | Procedure | Expected Result |
|---|---|---|
| Application launch | Run the application using Maven | The game window opens successfully |
| Tile movement | Press the arrow keys | Tiles move in the selected direction |
| Tile merging | Move two tiles with the same value together | Matching tiles merge according to the game rules |
| Score update | Merge tiles | The score updates |
| New tile creation | Make a valid move | A new tile appears on the board |
| Undo | Use the undo feature | The previous game state is restored |
| Settings | Open the settings panel | Game settings can be accessed |
| Board size | Change the grid size | The board uses the selected grid size |
| Game over | Continue until no valid moves remain | The game-over state is displayed |

These are manual functional checks. They do not represent confirmed automated test results.

### Automated Testing
To execute the automated tests, run:

```bash
./mvnw test
```

The project tests can be executed using Maven and JUnit.

During our verification, 37 tests were executed with 0 failures, 0 errors, and 0 skipped tests.
## 7. Troubleshooting

| Problem | Solution |
|---|---|
| Build fails because of Java version | Install JDK 25 and check `JAVA_HOME` |
| Maven Wrapper is not executable | Run `chmod +x mvnw` on macOS or Linux |
| JavaFX native libraries do not match the operating system | Use the Maven Wrapper and avoid overriding `javafx.platform` |
| Native packaging fails | Ensure the required platform packaging tools are installed |
| JPro browser profile does not run on Windows | The documented JPro setup supports macOS arm64 and Linux amd64/arm64, not Windows |

## 8. Additional Build Options

To create a ZIP distribution containing a custom runtime and the game:

```bash
./mvnw javafx:jlink
```

To create a native operating-system package:

```bash
./mvnw clean package javafx:jlink jpackage:jpackage
```

## 9. Conclusion

This guide provides the basic requirements and instructions for setting up, building, running, and manually checking the 2048FX application.