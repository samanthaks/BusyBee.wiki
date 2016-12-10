A requester will be able to delete their request before it has been accepted by a runner. 

1. User signs in and creates a new valid task, views it and deletes it:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username: user1, password: pass1 |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Submit New Request” in navigation | User is redirected to Submit Request Page at “/new_task” with title “Post A New Request” and Form including title, details, weight, pick_up, drop_off label and input boxes |
| User enters title: New Task 1, details: This package contains clothing, weight: 1, pick_up: Wein, drop_off: Lerner | |
| User presses “Create” | Redirected to all tasks page. “Task successfully created!” in greentext and green text box. “New Task 1” by test, Status: New, Details: This package contains clothing, View Post (hyperlink). |
| User presses “View Post” | Directed to New Task 1 page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page. Delete Task in upper right corner.|
| User presses "Delete Task" (grey button in upper right corner) | Redirected to all tasks page. Green text and green flash box with "Task successfully deleted"| 


1. User signs in and creates a new valid task, views it and cannot delete it because someone has accepted his request already:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username: user1, password: pass1 |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Submit New Request” in navigation | User is redirected to Submit Request Page at “/new_task” with title “Post A New Request” and Form including title, details, weight, pick_up, drop_off label and input boxes |
| User enters title: New Task 1, details: This package contains clothing, weight: 1, pick_up: Wein, drop_off: Lerner | |
| User presses “Create” | Redirected to all tasks page. “Task successfully created!” in greentext and green text box. “New Task 1” by test, Status: New, Details: This package contains clothing, View Post (hyperlink). |
| User presses “View Post” | Directed to New Task 1 page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page. Delete Task is NOT in upper right corner. Runner information present|
| User exits | | 