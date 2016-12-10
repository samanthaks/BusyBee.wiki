A user will be able to click an “Accept Request” button that assigns them the task and displays the requester’s contact information. 


1. User signs in, views task page, selects a task to view and accepts the request:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username and password |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Tasks” in navigation | User is redirected to Tasks Page at “/tasks” with title “All Tasks” |
| User presses “View Post” for the task they want to do | Directed to Task page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page. "Accept Task" located above "Back to Tasks" Button |
| User presses "Accept Task" | Page reloads. Green text and green box "Task Status Updated: Assigned to test1", "Runner: user" appears, "Status Assigned", "Complete Task" visible| 


2. User signs in, views task page, selects a task to view but task is already taken:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username and password |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Tasks” in navigation | User is redirected to Tasks Page at “/tasks” with title “All Tasks” |
| User presses “View Post” for the task they want to do | Directed to Task page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page. "Accept Task" IS NOT FOUND, "Runner: user" and "Status Assigned" is present |
| User exits | | 


3. User signs in, views task page, selects a task to view and completes the request:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username and password |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Tasks” in navigation | User is redirected to Tasks Page at “/tasks” with title “All Tasks” |
| User presses “View Post” for the task they want to do | Directed to Task page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page. "Complete Task" located above "Back to Tasks" Button |
| User presses "Complete Task" | Page reloads. Green text and green box "Task Status Updated: Completed
", "Status Complete"| 
