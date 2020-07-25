Welcome to the Issue_tracking_system_JIRA_java wiki!
It is simple version of issue tracking enginelike JIRA, Trello, and Bugzilla. A typical use of this is to track bugs to fix and new features to implement. 

Assumptions and Design Decisions:

The design of the program is divided into the following parts:
Data Models: Entity, User, Comment, Issue
User, Comment and Issue all extend Entity class
Every data model has a unique Id of type UUID.
Every Issue has a map of comments that represent the comments on that Issue
Every User has a map of Issues currently assigned to him/her
There is one more data model representing all the states of an issue in the form of an Enum which does not extend the Entity class
Connections: 
Every Issue has ChangeHistory, Status, Owner, Creation time and a list of comments.
Every User has a list of Issues assigned to him.
Every comment is connected to an issue.
Behaviors:
When an issue is created, it’s status is TODO and it’s creation time is set to current time.
When a user is assigned to an issue, the status of the issue is updated to INPROGRESS as well as an entry is made into the issue’s change history.
When the issue is moved to DONE status, we record the end time of the issue.

2 A brief description of what sort of testing has been performed. 

I tested the code using some pre-created scenarios that can be triggered by an interactive command line interface. 

There is also an option to create a custom scenario as per the user’s choice in the interactive interface.

The interactive command line interface has the following options:

Select following scenarios for testing:
1. Custom Scenario
2. Create issue, Create user, Assign user to issue, Change status of issue with a  comment, Change Status of issue without a comment,Record start time, Record end time, Record duration and Record change history of issue
3. Create an issue, Create a user, Add a comment to the issue & display all comments
4. Create an issue, Create a user, Display all issues and users in the system
5. Create a user, Display name of the user, Assign existing issue to user, Display issues assigned to user, Remove the assigned issue
6. Create a user, Display name of the user,  Add comment by user to an existing issue, Display all comments by the user & Remove a particular comment
7. Create a new comment, Display the comment, Display comment creation time & Display owner of comment
8. Create an issue, Create a user, Assign issue to user, Display user assigned to issue, Change status of issue with a comment, Change status of issue without a comment, Display status of issue & issue's creation time.


