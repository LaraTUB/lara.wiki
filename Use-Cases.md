Thursday after 17:00
Next meeting with Tim on the 12.2.

Use Cases:
* list issues in repository X
* Filters (issues assigned to me, latest issues, ...)
* Add a comment to an Issue
* Github Projects (listing, creating, moving cards, select projects within repo/organisation)
* Stats / Insights
* Pull Requests (review, comment)
* Lates Commit/Branch etc
* Read out Issue (summarize)
* "Vague Things" (What can i do? Anything important for me?)


***


Welcome Message:

**Lara:** Hi, I'm Lara. How can I help you?


***


* list issues in repository X

**User:** List all issues of the lara repository.

**Lara:** Ok, _Name_. There are 4 open issues. Should I read them all out?

**User:** Yes.

**Lara:** Ok, the first _issue number_ #: _issue title_.

_ -- loops through -- _

// Problem: Lara might be talking for a while

// Maybe Lara should respond differently depending on the amount of issues. So if e.g. there are more than 10 issues, Lara could ask if the user is looking for anything specific


***


* Filters (issues assigned to me, latest issues, ...), "Vague Things"

**User:** Which issues are due today?

**Lara:** You have 5 issues due today. Should I read them?


**User:** Do I have any new assignments?

**Lara:** Hi *Name*, you have been assigned 3 new issues, one of them is critical and is due tomorrow. 
// Lara states number of issues and states if any of them are of high priority and/or if they are due within the next three days.

**User:** What is the critical one?

**Lara:** Ok, *assignee name* assigned you the following issue: *issue #:title*.
	  *reads body of issue* // What to do if large amounts of code/pictures.

**User:** What was that issue we looked at yesterday? // Maybe "that issue concerning docker" + issue I opened

**Lara:** We looked at these five issues


***


* Add a comment to an Issue

**User:** Read me issue #21

**Lara:** *assignee name* assigned you the following issue: *issue #:title*

**User:** ...


***


* Github Projects (listing, creating, moving cards, select projects within repo/organisation)
// The Projects are pretty customizable, how much knowledge does the user need to have?

**User:** What Projects are there for Repository x

**Lara:** There are 10 projects.


**User:** Which Columns are there?

**Lara:** This Project has the columns "ToDo", "In progress" and "Done"


**User:** Which Cards are in the "ToDo" Column

**Lara:** There are 3 cards in the "ToDo" Columns. Shall I read them for you?

**User:** Sure.

**Lara:** *reads titles of cards*

**User:** Read the body of card x

**Lara:** *reads body*


***


* Stats / Insights

**User:** Tell me my average commit rate.

**Lara:** You have made an average of 5 commits per day, althought you peaked in December with 10 commits per day.


***


* Pull Requests (review, comment)
// Is this really a use case?


***


* Lates Commit/Branch etc
// Maybe warning 


***


* Read out Issue (summarize)
// Goal of **User:** Search for issue by keyword to assign to oneself

**User:** What are the issues concerning xxx?

**Lara:** I have found 15 issues concerning xxx, should I read the first three for you?

**User:** Yes, please.

**Lara:** *reads titles of issues -> issue #:title*. Should I read three more?

**User:** Yes.

**Lara:** *reads titles of issues -> issue #:title*. Should I read three more?

**User:** Read me the description of issue #22.
