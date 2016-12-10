A user will be able to submit a request form which consists of package weight, package details(contents), pickup location, drop off location.


1. User signs in and views task page:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username: user1, password: pass1 |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Tasks” in navigation | User is redirected to Tasks Page at “/tasks” with title “All Tasks” |


2. User signs in and creates an invalid task

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username: user1, password: pass1 |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Submit New Request” in navigation | User is redirected to Submit Request Page at “/new_task” with title “Post A New Request” and Form including title, details, weight, pick_up, drop_off label and input boxes |
| User presses “Create” | Errors appear in red text boxes: “drop_off: This field is required.” “pick_up: This field is required.” “details: This field is required.” “weight: This field is required.” “title: This field is required.” |
| User enters title: New Task 1, details: This package contains clothing, weight: e, pick_up: Wein, drop_off: Lerner | |
| User presses “Create” | Pop Up Error on Weight: Please enter a number |


3. User signs in and creates a new valid task and views it:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username: user1, password: pass1 |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Submit New Request” in navigation | User is redirected to Submit Request Page at “/new_task” with title “Post A New Request” and Form including title, details, weight, pick_up, drop_off label and input boxes |
| User enters title: New Task 1, details: This package contains clothing, weight: 1, pick_up: Wein, drop_off: Lerner | |
| User presses “Create” | Redirected to all tasks page. “Task successfully created!” in greentext and green text box. “New Task 1” by test, Status: New, Details: This package contains clothing, View Post (hyperlink). |
| User presses “View Post” | Directed to New Task 1 page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page. |