The main goal of this section is to establish and explain the processes, procedures, tools and tests that the team will follow and use during the project to ensure that the final product is as good and as fun as possible in terms of quality and User Experience.


# Index:
* [**Bug Report**](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#bug-reports)
    * [Tools used](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#tools-used)
    * [Reporting the bug](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#reporting-the-bug)
	   * [_Reproduce_](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#1reproduce)
	   * [_Search for duplicates_](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#2search-for-duplicates)
	   * [_Report the bug_](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#3report-the-bug)
	   * [_Extra rules & procedure_](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#4extra-rules--procedure)

* [**Delivery protocol**](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#delivery-protocol)
    * [External milestones](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#external-milestones)
    * [Internal Milestones & Sprints](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#internal-milestones--sprints)

* [**Processes & Workflow for Quality assurance and Testing**](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#processes--workflow-for-qa-and-testing)
    * [Internal QA test](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#internal-qa-test)
    * [External QA test](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#external-qa-test)
    * [Ux test](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#ux-test)
    * [Bug Fixing](https://github.com/x-mat-studio/Project-2/wiki/QA-Plan#bug-fixing)

<br><br>
# Bug Report
<br>

## Tools used
Our team will use [HacknPlan](https://app.hacknplan.com/login) as the platform to report and track bugs. A board called _**Bug Report**_ will be created and all the bug management will happen there. Every bug will be represented as a task and will be reported following detailed rules and a template detailed below.
<p align="center">
<img src="https://raw.githubusercontent.com/x-mat-studio/Project-2/Wiki/QA%20Plan/HacknPlan.PNG">
</p>
<br>

## Reporting the Bug
When a possible bug is detected in the game, the following procedure has to be followed:

### 1. Reproduce
The person who finds the bug will have to try to reproduce the bug as many times as possible to determine its trigger and get as much information of it as possible.
 
### 2. Search for duplicates
Duplicates of the bug have to be searched for, going to the BUG REPORT board at HacknPlan.<br>
The bug does not have to be written down if it has already been reported before.
If the bug has already been reported and marked as solved but has been found again in a later version of the game, it can be marked as unsolved again.
 
### 3. Report the bug
To report a bug a new task in the bug report board has to be created by the person who reports it. The title of the task has to be a brief description of the bug (here: _Bug Template_).<br>
<p align="center">
<img src="https://raw.githubusercontent.com/x-mat-studio/Project-2/Wiki/QA%20Plan/CreateTask.PNG">
</p>
The bug’s category can be chosen depending on the field of the game it affects the most to make it easy to assign a person to fix it although a specific one is not needed. Otherwise the bug should be marked with the _bug_ category as seen in this template. <br>
Once the task is created the person reporting the bug will have to add the details to the report. To do that the created task will have to be clicked and its description will have to be edited to match the template below:<br><br>

<p align="center">
<img src="https://raw.githubusercontent.com/x-mat-studio/Project-2/Wiki/QA%20Plan/BugTemplate.png">
</p>
<br><br>
 
> The **build parameter** will have to be completed with the version of the game in which the bug has been found.<br><br>

> The **step by step parameter**  will have to be completed with the set of actions that will have to be performed in order to reproduce the bug.<br><br>

> The **actual result parameter**  will have to be completed with a detailed explanation of what happens when following the steps.<br><br>

> The **expected result parameter**  will have to be completed with an explanation of what should happen when following the steps.<br><br>

> The **current status parameter**  will have to be completed with the next nomenclature:
> * If solved: _SOLVED / date / person who solved the bug._
> * If not solved: _NOT SOLVED_<br><br>

> It will also be required for the person reporting the bug to choose the bug importance:
> * **Urgent:** Game Crashing Bug
> * **High:** Game Freezing Bug
> * **Normal:** Unexpected behavior, affects gameplay
> * **Low:** Unexpected behavior, only aesthetic.<br><br>
<br> 

### 4. Extra rules & procedure

The current status of the bug in the description can be updated when necessary.<br>
All the unsolved bugs will be located in the _Planned_ panel of the board.<br>
The team members may be assigned a bug to fix by the QA manager. The team members will also be able to assign themselves to a bug if that bug has not been assigned to anyone yet.

When someone starts fixing a bug that person or the QA manager can move the task to the _In Progress_ panel. Once a bug is solved the assignee or the QA manager will have to move it into the _Testing_ panel. The QA manager will organize further testing at the end of the week to revise all solved bugs during that week and then move those to the _Completed_ panel once verified. <br><br>

The following rules have to be followed when a bug is found again after being solved:
1. The bug task will have to be moved from _Completed_ to _Planned_
2. The bug description will have to be edited, not modifying the previous description but adding a new report after it such as:<br><br>

<p align="center">
<img src="https://raw.githubusercontent.com/x-mat-studio/Project-2/Wiki/QA%20Plan/ReopenBug.png">
</p>

<br><br>
# Delivery Protocol
<br>

## External Milestones
A major QA testing session of the game with all the team members involved will happen 1 week before every external milestone. At least 1 UX test and 1 external QA test will be performed,too. A stable build of the game will be delivered at least 3 days before each external milestone.<br>
External milestones:
* **Vertical Slice** _(April 23 2020)_
* **Alpha** _(May 17 2020)_
* **Gold** _(1 June 2020)_
<br>

## Internal Milestones & Sprints
**A build of the game will be released every saturday(2x Sprint).**<br>
 A small QA test session with only 3 to 4 team members will be performed every sunday, focusing mainly on testing the bugs that have been solved during that week to confirm their status and to find new unidentified bugs. <br>
At the end of each sprint, the team will perform a QA testing session to evaluate the gameplay and mechanics of the game.
 
<br><br>
# Processes & Workflow for QA and testing
<br>

## Internal QA test
A game testing session will be performed with the latest build. 
For small tests some members of the team will play for around ~30 min to test the game. They will check that every bug marked as solved during the week is indeed fixed. They will also search for new bugs during the playtest.
For big tests the team will play for around 45 to 60 min, searching for bugs and evaluating the whole gameplay experience.
<br>

## External QA test
A game testing session with the latest build like the internal test but involving external testers instead of team members. <br>
The duration of the test will be between 30 to 60 min. <br>
This test provides a valuable different approach to testing the game as the testers are not involved in the development process and so think and act differently than the developers themselves when playing the game. This can bring to light possible bugs that otherwise would be hidden. Testers will be chosen by the team members.
<br>

## UX test
This kind of test is not intended to find bugs but to evaluate the user experience when playing the game. <br>
Testers will be proposed by team members at least 1 week before the test. The team will then decide if the person fits a number of requisites that will be discussed beforehand and then contact the potential tester. If the tester agrees to perform the test, a team member and the tester will have a meeting and perform the test.
<br><br>

The test will consist of 5 different parts:
> * **Introduction** _(3 min)_: the team member conducting the test will greet the tester and describe the playtesting process that will be followed.
> * **Pre-Play** _(5 min)_: a series of questions will be made to the tester to further know the tester player profile.
> * **Play** _(20 min)_: the person in charge of the test will let the tester play for about 20 min without giving them directions. The person in charge will be sitting behind the tester and taking notes when necessary. The tester will be told to use the thinking aloud technique when possible.
> * **Post-play** _(15 min)_: the tester will be given a questionnaire to answer that covers the following points:
>     
>         What they think about the game?
>         What  they would improve on the game?
>         What are the game strong points in their opinion?
> * **Wrap Up** _(2 min)_: the person in charge will thank the tester for their contribution in helping improve the game and finish the test.

<br>

The total duration of the test will be ~45 min. After the test the person in charge will have a meeting with the rest of the team to explain how the test went and give them the answered questions, questionnaire and notes taken to make a conclusion about the overall user experience and what can be further improved in the game.
<br><br>

## Bug Fixing
Bug fixing will be a priority during the week and thus when finishing a task the members of the team will look for unfixed bugs to solve as soon as possible. The QA manager and the team leader can also assign a person to work on a certain bug when needed. <br>
Once a bug is fixed, that bug status will be updated accordingly and the bug will be moved into the corresponding tab in HacknPlan following the bug report guidelines.
<br><br>

## Workflow
Implications and workflow for QA tests:
<br>

<p align="center">
<img src="https://raw.githubusercontent.com/x-mat-studio/HeartsOfGreed/Wiki/QA%20Plan/QA%20Workflow.png">
</p>
<br>

Implications and workflow for Ux tests:
<br>

<p align="center">
<img src="https://raw.githubusercontent.com/x-mat-studio/HeartsOfGreed/Wiki/QA%20Plan/UX%20Workflow.png">
</p>

<br> <br> <br>
***
> * Go to the [Previous Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Tech-Design-Document) or the [Next Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Production-Plan).<br> 
> * Return to [Main Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki). 
***
> _We are not the owners of all the information or images of this wiki, however you can use the information on this wiki for non-commercial projects._
***