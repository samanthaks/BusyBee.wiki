A runner will be able to give requester a rating between 1-5 and submitting comments by filling out an optional comment box which is viewable on the requester’s profile


1. User signs in, views task page, selects a task to view and cannot begin review because author has not approved task completion:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username and password |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Tasks” in navigation | User is redirected to Tasks Page at “/tasks” with title “All Tasks” |
| User presses “View Post” for the task they want to do | Directed to Task page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page. "Submit Review of Author" is NOT present|
| User exits.| | 


1. User signs in, views task page, selects a task to view and leaves a review for the author:

| Steps | Expected Output |
|-------|-----------------|
| User enters website on home page “/” | Home Page: “Welcome to BusyBee” |
| User presses “Login” in nav bar | Form with username and password input labels and boxes, Sign In and Sign Up submit boxes |
| User enters username and password |  |
| User presses “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green text box. Navigation buttons are “Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
| User presses “Tasks” in navigation | User is redirected to Tasks Page at “/tasks” with title “All Tasks” |
| User presses “View Post” for the task they want to do | Directed to Task page. Contains all task information, and Author information with test1 as author. “Back to Tasks” button at bottom of page. "Submit Review of Author" is present above "Back to Tasks" button|
| User presses "Submit Review of Author" | directs to submit author review page. with form for author_rating and author_comment | 
| User enters author_rating: 5 and author_comment: "great" |  |
| User presses "Submit review" | Redirects back to task page. Green text and green flash box "Form Submitted!"
 |