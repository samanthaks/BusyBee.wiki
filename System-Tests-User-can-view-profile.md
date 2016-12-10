A user will be able to view user information on a profile page. 

1.  User successfully logs in and views profile

    | Steps                                     | Expected Output                    |
    |-------------------------------------------|------------------------------------|
    | User enters website on home page “/”      | Home Page: “Welcome to BusyBee”    |
    | User presses “Log In”  | Form with username and password input labels and boxes, Sign In and Sign Up submit buttons |
    | User enters username: user1, password: pass1 |          |
    | User submits form by pressing “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green textbox. Navigation buttons are Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |
    | User presses “Your Profile” in navigation bar | Redirected to user’s profile “/user/user1”. User’s username: user1, Email: user1@test.com, # of Tasks completed: 0, Reviews. Navigation buttons are Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout”  |


2.  User enters profile link without signing in  

    | Steps                                     | Expected Output                    |
    |-------------------------------------------|------------------------------------|
    | User enters website on profile page “/user/user1”      | Redirected to Sign In Page, red text in red box "You need to be logged in to access this page"    |