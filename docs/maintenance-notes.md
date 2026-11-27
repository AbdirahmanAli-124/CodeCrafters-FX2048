\# Maintenance Notes – 2048FX



\## 1. Project Overview



2048FX is a JavaFX desktop implementation of the 2048 puzzle game. The project is maintained by Bruno Borges, with contributions from other developers.



The source code is organised into several main packages:



\- `game` – Contains the core game logic, including movement, grid operations, timers and undo functionality.

\- `persistence` – Handles saved records, sessions and user settings.

\- `settings` – Contains configuration options such as animation speed, autosave mode and grid size.

\- `ui` – Contains the user interface components, including the game board, toolbar, settings panel and status bar.



The project uses Java and JavaFX and is built with Maven.



\## 2. Maintenance Practices



The following practices are recommended when maintaining 2048FX:



\### 2.1 Understand the Existing Code



Before modifying the application, inspect the relevant classes and understand how they interact. Changes to game logic should be checked against related classes and existing tests.



\### 2.2 Keep Changes Focused



Make small, specific changes rather than modifying several unrelated components at once. This makes changes easier to review, test and maintain.



\### 2.3 Maintain Existing Functionality



When modifying game logic, settings, persistence or user interface components, check that existing functionality continues to work as expected.



\### 2.4 Use Automated Tests



Run the automated test suite after making changes:



```bash

./mvnw clean test

```



Review the test results and investigate any failures before submitting changes.



\### 2.5 Keep Documentation Updated



Update relevant documentation when project structure, setup instructions or maintenance procedures change.



\## 3. GitHub Collaboration Workflow



The group uses the following workflow to manage contributions:



1\. Update the local `development` branch.

2\. Create a separate feature branch for the assigned task.

3\. Make changes only to the files related to the assigned task.

4\. Review the changes using Git diff.

5\. Commit the changes with a clear commit message.

6\. Push the feature branch to GitHub.

7\. Open a pull request targeting `development`.

8\. Allow the group leader to review the changes and check the automated tests.

9\. Merge the pull request after approval.



Members should avoid making direct changes to `main` or `development`.



\## 4. Observed Maintenance Consideration



During the group's testing process, the automated test output included messages indicating that `settings.properties` could not be found.



This message appeared during settings-related tests. The test run nevertheless completed successfully, with 37 tests, 0 failures, 0 errors and 0 skipped.



The message should be investigated if it continues to appear or affects application behaviour. It should not automatically be treated as a confirmed application defect.



\## 5. Maintenance Verification Checklist



Before submitting a maintenance change, use this checklist:



\- \[ ] Confirm the correct feature branch is being used.

\- \[ ] Inspect the modified files.

\- \[ ] Review the changes using `git diff`.

\- \[ ] Check that no unrelated files were modified.

\- \[ ] Run `./mvnw clean test`.

\- \[ ] Review the test results.

\- \[ ] Launch the application when the change affects runtime behaviour.

\- \[ ] Check that existing functionality still works.

\- \[ ] Update documentation where necessary.

\- \[ ] Commit and push the changes.

\- \[ ] Create a pull request targeting `development`.



\## 6. Conclusion



Maintaining 2048FX requires understanding its game logic, persistence, settings and user interface components. Focused changes, automated testing, clear documentation and the team's GitHub review workflow help keep the project reliable and maintainable.



These notes provide a practical reference for future maintenance and verification work.

