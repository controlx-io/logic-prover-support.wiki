# Documentation

## Introduction

Welcome to the PLC Logic Prover docs!
PLC Logic Prover is a tool with a suite of action units which with the right combination allows testing almost any PLC logic. It helps you to improve the quality of your PLC program.

## Getting Started

### Definitions
**Action Unit** - An action which performs a change when the test is running. There are a few types of predefined actions, such as Set Values, Check Values, etc. Action Units  have their own. The config has three sections: general section, execution parameters, post-execution parameters and the save changes button. Not all predefined Action Units have all listed sections. For example, Set Values have a general section, execution parameters and a save changes button.

**Action Set** - is a group of Action Units. Action Units can be grouped by the user's preference. Action Set specifies execution order Action Units.

**Test Case** - includes Action Sets and table of PLC Tags. Test Case specifies the execution order of Action Sets.

**Output Log** - is an execution log as a result of individual Action Units.

**Test Builder** - a window to design Test Case.

**Test Runner** - a window to run Test Case and display Output Log.

### Navigating the app

#### Test Builder

The main window of the app is called Test Builder. This window allows creating a test case of the project. The test case consists of Action Sets and Action Units.

Test Builder has the following sections:
* Toolbar
* Workspace
* Status bar

![Screenshot 2025-01-10 at 2 47 36 PM](https://github.com/user-attachments/assets/24b50b15-7e72-4bcd-87ee-4c415df933c3)

**Toolbar**

1. Project-related actions:
  * New - click to create a new Action Unit, Action Set or New Project.
  * Tags - is a page with a list of tags used in the test case. 
  * [cube icon] - Project config. It opens a dialog window for project and PLC communication settings.
  * Project Name
2. External actions:
  * Test Runner button - opens the Test Runner window.

**Workspace**

3. Test Case tree. The case represents the order of the actions. The order can be changed by adding Action Units/Sets or by clicking the edit button. Action Sets have "More menu" with the following functions:
  * Add Action Unit
  * Edit
  * Delete
4. The active Action Unit is highlighted and displayed in the configuration panel.
5. Configuration panel. It allows configuring an active Action Unit. Changes to configuration panels need to be saved by clicking the Save button.
6. Shows recent result of Action Unit.

**Status bar**

Status bar has miscellaneous UI controls on the left and additional information on the right.
* Left section
  * App configuration - provides options on time delays between PLC comms requests, Action Units and Action Sets.
  * Hide and show the side panel with the test case tree.
* Right section
  * Spinner - indicates the current test is in progress (not shown on the picture).
  * Help section - links to documentation and GitHub Issue Tracker

#### Test Runner
The Test Runner window displays the log during the test process.

![Screenshot 2025-01-10 at 2 55 34 PM](https://github.com/user-attachments/assets/dd595caf-9cce-44b2-84ac-19c0da6d2008)

Test Runner has the following sections:
* Toolbar
* Output Log

**Toolbar**
1. Save as text - Allows saving the output log as a text file for the future reference. The file content is an exact copy of the Output Log section. It can include multiple test outputs.
2. This section represents Test Runner status and control:
  * Start Runner / Abort Runner - is a control button to start or stop test execution.
  * [bell icon] - indicates the status of Test Runner before execution. If it's red, then there are errors in Test Builder and it needs to be fixed before running the test.

**Output Log**

The top section of the section has a progress bar and indicates its progress. On the right of the section there are count badges of skipped, passed and failed actions and [bin icon] to clear the Output Log.

3. This window shows the log of Test Runner. The log shows which test PASSed and which is FAILed. Read more in the Results section below.

