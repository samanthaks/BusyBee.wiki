A requester will be able to confirm that the task has been finished and the status of the task changes from “in progress” to “complete”

1. User signs in, views task page, selects their task to view and is unable to confirm as runner has not selected complete task yet:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username and password |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Tasks” in navigation | User is redirected to Tasks Page at “/tasks” with title “All Tasks” |
| User presses “View Post” for the task they want to do | Directed to Task page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page.  "Approve Completed Task" NOT FOUND |
| User exists.| | 


1. User signs in, views task page, selects their task to view and is confirms task completion:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username and password |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Tasks” in navigation | User is redirected to Tasks Page at “/tasks” with title “All Tasks” |
| User presses “View Post” for the task they want to do | Directed to Task page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page. "Approve Completed Task" button is above "Back to Tasks" button|
| User selects "Approve Completed Task" | Page refreshes. Status changed to Completed and accepted. Green text and green flash box "Task Status Updated: Completed & Accepted"| 