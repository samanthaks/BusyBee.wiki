A user will create an account with an email, username, password and contact information (phone email). A user will log in with their username and password if they have already signed up.

1. User signs up with valid email: 

    | Steps                                     | Expected Output                    |
    |-------------------------------------------|------------------------------------|
    | User enters website on home page “/”      | Home Page: “Welcome to BusyBee”    |
    | User presses “Sign Up” in navigation bar  | Form with email, username and password input labels and boxes, Sign In and Sign Up submit buttons. |
    | User enters email: user1@test.com, username: user1, password: pass1 |          |
    | User submits form by pressing “Sign Up” | Redirected to login page. “Thanks for registering. Please Log In”  in green text and green text box. Navigation buttons are “Home”, “Login”, “Sign Up" |



2. User signs up with invalid email

    | Steps                                     | Expected Output                    |
    |-------------------------------------------|------------------------------------|
    | User enters website on home page “/”      | Home Page: “Welcome to BusyBee”    |
    | User presses “Sign Up” in navigation bar  | Form with email, username and password input labels and boxes, Sign In and Sign Up submit buttons. |
    | User enters email: user1@test, username: user1, password: pass1 |          |
    | User submits form by pressing “Sign Up” | “Invalid Email Address” in red text and red text box flashes on screen. |


3. User signs up with already registered email

    | Steps                                     | Expected Output                    |
    |-------------------------------------------|------------------------------------|
    | User enters website on home page “/”      | Home Page: “Welcome to BusyBee”    |
    | User presses “Sign Up” in navigation bar  | Form with email, username and password input labels and boxes, Sign In and Sign Up submit buttons. |
    | User enters email: user1@test.com, username: user1, password: pass1 |          |
    | User submits form by pressing “Sign Up” | “Email already exists, choose another!” in red text and red text box. Navigation buttons are “Home”, “Login”, “Sign Up” |


4.  User successfully logs in

    | Steps                                     | Expected Output                    |
    |-------------------------------------------|------------------------------------|
    | User enters website on home page “/”      | Home Page: “Welcome to BusyBee”    |
    | User presses “Log In”  | Form with username and password input labels and boxes, Sign In and Sign Up submit buttons |
    | User enters username: user1, password: pass1 |          |
    | User submits form by pressing “Sign In” | Redirected to home page. “Logged in successfully!” in green text and green textbox. Navigation buttons are Home”, “Tasks”, “Submit New Request”, “Your Profile”, “Logout” |


5. User logs in with unregistered username and password. 
    
    | Steps                                     | Expected Output                    |
    |-------------------------------------------|------------------------------------|
    | User enters website on home page “/”      | Home Page: “Welcome to BusyBee”    |
    | User presses “Log In”  | Form with username and password input labels and boxes, Sign In and Sign Up submit buttons |
    | User enters username: user5, password: pass5 |          |
    | User submits form by pressing “Sign In” | “User does not exist. Please Sign Up” in red text and red textbox. Navigation buttons are “Home”, “Log in” , “Sign Up” |


6. User logs in with valid username: user1 but invalid password: pass2 
    
    | Steps                                     | Expected Output                    |
    |-------------------------------------------|------------------------------------|
    | User enters website on home page “/”      | Home Page: “Welcome to BusyBee”    |
    | User presses “Log In”  | Form with username and password input labels and boxes, Sign In and Sign Up submit buttons |
    | User enters username: user5, password: pass2 |          |
    | User submits form by pressing “Sign In” | “Wrong password!” in red text and red textbox. Navigation buttons are “Home”, “Log in” , “Sign Up” |


7. User logs in with username: user1 and a blank password
    
    | Steps                                     | Expected Output                    |
    |-------------------------------------------|------------------------------------|
    | User enters website on home page “/”      | Home Page: “Welcome to BusyBee”    |
    | User presses “Log In”  | Form with username and password input labels and boxes, Sign In and Sign Up submit buttons |
    | User enters username: user5, password:  |          |
    | User submits form by pressing “Sign In” | “Wrong password!” in red text and red textbox. Navigation buttons are “Home”, “Log in” , “Sign Up” |


    