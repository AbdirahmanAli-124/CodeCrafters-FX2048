# Testing Guide

## 1. Overview

This guide explains how to run and verify the automated tests for the CodeCrafters FX2048 project. The project uses Maven for build automation and JUnit Jupiter for automated testing.

## 2. Testing Framework and Configuration

The testing configuration is defined in the project's `pom.xml` file.

- **Testing framework:** JUnit Jupiter 6.1.3
- **Test execution:** Maven Surefire Plugin 3.6.1
- **Build tool:** Maven Wrapper
- **Test source directory:** `src/test/java`

The test suite contains 10 test classes covering game logic, user interface components, settings, and persistence.

## 3. Running the Tests

Open a terminal in the project root directory and run:

```bash
./mvnw clean test
```

This command:
1. Removes previously generated build files using `clean`.
2. Compiles the project and its test classes.
3. Executes the automated tests through Maven Surefire.

The Maven Wrapper (`mvnw`) allows the project to use its configured Maven version without requiring a separate Maven installation.

## 4. Latest Verified Test Result

The following result was obtained by running `./mvnw clean test` on 27 November 2026.

| Result | Count |
|---|---:|
| Tests run | 37 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |

**Build status: BUILD SUCCESS**

The test execution completed successfully in approximately 2.696 seconds.

## 5. Test Classes and Coverage Areas

The test classes are organized into the following packages:

### Game Logic

Located in `src/test/java/io/github/brunoborges/fx2048/game/`.

- `GameModelTest.java`
- `UndoManagerTest.java`
- `GameTimerTest.java`

These tests cover the game's model and related game-management components.

### User Interface

Located in `src/test/java/io/github/brunoborges/fx2048/ui/`.

- `ToolbarPanelTest.java`
- `GamePaneTest.java`
- `SystemStatusBarTest.java`

These tests cover the listed user-interface components.

### Settings

Located in `src/test/java/io/github/brunoborges/fx2048/settings/`.

- `AnimationSpeedTest.java`
- `AutoSaveModeTest.java`

These tests cover animation-speed and auto-save settings.

### Persistence

Located in `src/test/java/io/github/brunoborges/fx2048/persistence/`.

- `UserSettingsTest.java`
- `RecordManagerTest.java`

These tests cover user-settings and record-management components.

## 6. Interpreting Test Results

Maven displays a test summary after execution.

- **Tests run:** Total number of tests executed.
- **Failures:** Tests that executed but produced results different from their expected outcomes.
- **Errors:** Tests that could not complete because of an unexpected execution problem.
- **Skipped:** Tests that were not executed.

A successful build with zero failures and errors indicates that the executed automated tests passed. However, passing tests do not guarantee that every feature is free from defects. Manual testing and further verification are still important.

## 7. Troubleshooting

If the test command does not run:

- Confirm that Java is installed by running `java -version`.
- Confirm that you are in the project root directory, where `mvnw` and `pom.xml` are located.
- On macOS or Linux, ensure the Maven Wrapper is executable. If necessary, run:

```bash
chmod +x mvnw
```

- Check the Maven output for compilation errors or failed tests.

## 8. Conclusion

The CodeCrafters FX2048 project provides an automated test suite using JUnit Jupiter and Maven Surefire. The latest verification completed with 37 tests, zero failures, zero errors, and zero skipped tests. Running `./mvnw clean test` provides a repeatable way to check the project's automated tests after changes.