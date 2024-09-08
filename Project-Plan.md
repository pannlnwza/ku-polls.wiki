# KU Polls Project Plan 

Author: Pattapon Gowanit  
Revised: 20 Aug 2024

## Statement of Work

The project will produce a web application for conducting polls and surveys that satisfies 
the requirements as specified in [[Requirements]].  The application will be written in Python and runnable
on Windows, Linux, or MacOS hosts containing the required software.

## Development Process

The development will use an iterative process with 4 iterations. Each iteration has a length of one week starting on Monday and ending on Sunday.

## Project Documents

Project documents and technical documents are stored in the project wiki on GitHub.

Project documents include:
- [[Project Plan]]
- [[Requirements]]
- [[Vision and Scope]] statement
- Iteration Plan for each iteration
- Summary of Retrospectives
- Software design documents

Tasks and other work for each iteration are recorded in a Github Project attached to the repository. The Github Project contains a Task Board for each iteration. 

The GitHub issue tracker is used to record defects and other issues. 

## Workflow

Each iteration starts on Monday and ends on Sunday. 

- At the start of each iteration, the Vision, Project Plan, and Requirements are reviewed and updated. 
- A goal for the iteration and at least 1 milestone are defined and written in the Iteration Plan.
- Major work for the iteration is defined and recorded in the Iteration Plan.
- The application design is reviewed and revised (if needed) for new features to be added. 
- The Iteration Plan, including the goal, milestone(s), and major work, is added to the wiki.
- Tasks are defined and written in the Project Backlog on GitHub.
- A GitHub *Task Board* for this iteration is created to track work in this iteration.
- *Github Flow* is used to manage code. 
  - For each iteration a new branch is created from `main` and work is committed to that branch.
  - At the end of the iteration, after the work is tested a Pull Request is opened to initiate a final review.  
  - When the work is satisfactory, the branch is merged into `main` and the Pull Request is closed. *Note: Github can do both of these in one click.*
- Defects and other issues are recorded in a GitHub *Issue Tracker*.
  - *Note: GitHub can automatically add Tasks to the issue tracker, too.*

## Technology and Tools

- The application is written in Python using the Django framework.
- Github Wiki for project documents.
- Github Project for backlog, task planning, and task board iteration work management.
- PyCharm IDE for coding and running tests.


## Timeline

|   Week    | Major Work and Features |
|:---------:|-------------------------|
|     1     | Learn the fundamentals of creating a web application using Django. |
|           | App displays a list of recent poll questions. |
|           | Detail page for each poll question displays the question and a list of choices.|
|           | Visitors can choose a poll question and submit a "vote" on it. His/her selection is counted toward the total.|
|           | The poll questions, responses, and vote count are saved in a database.|
|           | A UML class diagram of the domain model is added to the project wiki. |
|     2     | Apply page styling using CSS. |
|           | Separate sensitive configuration data from source code.|
|           | Add an end date to each poll question, specifying when voting closes, and ensure that users cannot vote on closed polls. |
|           | Improved Navigation. Can navigate between pages without voting and without using the browser "back" button. |
|           | Set up GitHub Actions to automatically run unit tests and display the build status using a badge in the README.md file. |
|           | Ensure that users attempting to access or vote on a closed or future-dated poll are redirected to the index page with a suitable error message. |
|     3     | Add authentication in order to vote. A visitor must authenticate ("log in") to submit a choice. |
|           | An authenticated user can view and change his/her previous "vote". |
|           | Unauthenticated visitors can view polls and results, but cannot vote. |
|           |  Unauthenticated users attempting to vote are redirected to the login page. |
|           | Log significant events such as user logins, logouts, vote submissions, failed login attempts, and errors. |
|     4     | Create data fixtures to initialize users and polls data.|
|           | Ensure application is runnable on different operating systems. |
|           | Create and test installation instructions. |
|           | Review, document, and cleanup all code. |

### Milestones

| Iteration | Milestone |
|:---------:|-----------|
|     1     | Application displays a list of active poll questions and detail pages with the choices available for each question. |
|           | A visitor can select and submit a choice ("vote") for a poll question. |
|           | Application correctly shows total "votes" for each choice in each poll. The results are persistent across app restarts. |
|           | Domain model established and recorded in wiki as a UML diagram. |
|     2     | Navigation links allow access to any page without using browser "back" button. |
|           | A visitor can view poll results without voting. |
|           | Sensitive configuration parameters and secrets can be modified without changing the source code. |
|           | Users attempting to vote on closed polls or view future-dated polls are redirected to the index page with error messages.|
|     3     | Revised domain class model that includes User and Votes owned by a User is recorded on the wiki. |
|           | Username-password authentication works. |
|           | Users are required to authenticate in order to vote. |
|     4     | Application runs on platforms meeting the software requrements. |
|           | Installation includes data to easily create initial user credentials and poll questions. |
