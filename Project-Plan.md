***

##### Author: Pattharamon Dumrongkittikule 6610545472  
##### Revised: 14-09-2024

***

# Statement of Work
This project is to create a Django web application named “KU Polls” for conducting polls and surveys, exclusively for the KU community.

The requirement for the application is described in [[Requirements]] and will be written in Python and runnable on Windows, Linux, or MacOS hosts containing the required software.

***

# Development Process
The development will use an iterative process with 4 iterations. Each iteration has a period of one week, starting on each Monday and ending on each Sunday.

***

# Project Documents
Project documents are stored in the [Project Wiki](../) on GitHub.

## Project documents
- [[Project Plan]]
- [[Requirements]]
- [[Vision and Scope]]
- Iteration Plan for each iteration
- Summary of Retrospectives
- Software Design Documents

Tasks and other work for each iteration are recorded in the GitHub Project attached to the repository. The GitHub Project contains a Task Board for each iteration. The GitHub issue tracker is used to record defects and other issues. 

***

# Workflow
Each iteration has a period of one week, starting on each Monday and ending on each Sunday.

- The Vision, Project Plan, and Requirements are reviewed and updated at the start of each iteration.
- A goal, major work, and milestone(s) of each iteration are defined and recorded in the Iteration Plan.
- For new features to be added, the application design is reviewed and revised (if needed). 
- The Iteration Plan, including the goal, milestone(s), and major work, is added to the Project Wiki.
- Tasks are defined and written in the Project Backlog on GitHub.
- A GitHub Task Board for each iteration is created to track work in that iteration.
- GitHub Flow is used to manage code. 
  - For each iteration, a new branch is created from `main` and their work is committed to that branch.
  - At the end of each iteration, a Pull Request is opened to initiate a final review after the work is tested.  
  - When the work is satisfactory, the branch is merged into `main` and the Pull Request is closed.
- Defects and other issues are recorded in a GitHub Issue Tracker.

***

# Technology and Tools
- The application is written in Python, HTML, and CSS using Django on PyCharm IDE.
- GitHub Wiki is for project documents.
- GitHub Project is for backlog, task planning, and iteration task boards.

***

# Timeline
|   Week    | Major Work and Features |
|:---------:|-------------------------|
|     1     | - Learning the fundamentals of creating a web application using Django. |
|           | - The application displays a list of recent polls and surveys. |
|           | - A detail page for each poll and survey displaying questions and lists of choices in the application. |
|           | - Any users can submit a vote on each question in the application. The selection is counted toward the total. |
|           | - Questions, responses, and vote counts are saved in the database. |
|           | - Applying the start date setting. |
|     2     | - Applying page styling. |
|           | - Separate sensitive configuration data from the source code.|
|           | - The improved polling period setting. |
|           | - The improved Navigation. Users can navigate between pages without voting or using a browser's back button. |
|           | - Unit tests for 'can_vote' and 'is_published'. |
|     3     | - Adding authentication to vote (login, logout, and signin). Users must authenticate (login) to submit their choices. |
|           | - KU Users can view questions and results and change their previous votes. |
|           | - Non-KU Users can view questions and results, but cannot vote. |
|     4     | - List of polls displays all published polls, and questions are sorted by date from the newest to the oldest. |
|           | - Creating data fixtures to initialize users and the data.|
|           | - Ensuring that the application is runnable on different operating systems. |
|           | - Creating and testing installation instructions. |
|           | - Reviewing, documenting, and cleaning up all code. |

***

# Milestones
| Iteration | Milestone |
|:---------:|-----------|
|     1     | - The application displays a list of active poll and survey questions and detail pages with the choices for each question. |
|           | - Any users can select and submit a choice (vote) for each available question. |
|           | - The application shows the total votes for each choice in each question accurately. The results are persistent across app restarts. |
|           | - Each question has a start date and is visible for users only on or after this date. |
|           | - Admin can add and change questions and choices through the admin interface. |
|     2     | - The application displays the end date of each question. |
|           | - If the end date is null, voting is allowed anytime after the start date. |
|           | - The start date has a default start date, which is the current date and time. |
|           | - 'is_published' returns True if the current date-time is on or after the question’s start date, use a local date/time. |
|           | - 'can_vote' returns True if voting is allowed for this question. |
|           | - Unit tests for 'can_vote' and 'is_published'. |
|           | - If an unallowed voting poll detail page is navigated, redirect to the polls index and show an error message on the index page. |
|           | - The website's base URL goes to the polls index page. |
|           | - 'Back to List of Polls' link on the polls detail page and voting results page. |
|           | - 'Vote again' link removal. |
|           | - 'Results' link for each question on the polls index page and the poll detail page. |
|           | - the appearance's improvements. |
|           | - Externalizing configuration data in settings.py. |
|     3     | - The revised domain class model that includes users and votes owned by each user is recorded on the Project Wiki. |
|           | - The application only allows authenticated users to vote and change their votes. |
|           | - Each authenticated user can only get one vote per poll. |
|           | - An authenticated user can change their vote on the poll during the voting period, and the new vote must replace the old vote. |
|           | - If an authenticated user selects a poll they have already voted on, the list of choices must show their previously selected. |
|           | - When an authenticated user submits a vote, there is a visual confirmation of their vote. |
|           | - Every user can login, logout, and signin. |
|           | - On all web pages, a link for login or logout must be shown. |
|           | - Log important events: login, logout, failed login, and submitting a vote. |
|     4     | - List of polls displays all published polls, not just the newest polls. |
|           | - All questions are sorted by date, from the newest to the oldest. |
|           | - Create a GitHub Action to automatically run unit tests, and include a status badge in README.md after the title line. |
|           | - Review and revise all of the questions as needed. |
|           | - Review and revise README.md as needed. |
|           | - Installation.md containing instructions for how to install and configure this application. |
|           | - Test the installation instructions. |
|           | - Using flake8 (with flake8-docstrings) to find and fix coding issues, incorrect docstrings, and unused imports. |
|           | - Create Data Fixtures (Data for Questions and Choices only, Data for Votes, The auth.user data in a file data/users.json). |
|           | - Create a “Release Candidate” Tag and Request Peer Review. |
|           | - Resolve & Close All Issues of the application. |
|           | - Create a Release 1.0.0 and Tag on GitHub. |

***

