## Completed Tests as of November 17, 2016
## /
* regular page load

## /login
* regular page load

## /signup
* regular page load
* valid credentials
* duplicate email
* duplicate username
* invalid login - username
* invalid login - password
* valid login

## /logout
* valid log out

## /tasks
* view w/o login
* view w/ login
* valid task posting

## /new_task
* view w/o login
* view w/ login

## /view
* view w/o login
* view w/o id#
* invalid id#
* valid id#
* user1 attempt to assign its own task
* user2 chooses to run task
* another user wants to run task same task as user2
* another user wants to update same task (not user2)
* user2 updates task to Complete
* another user tries to update task to Complete & Accepted (not author)
* user1 updates task to Complete & Accepted
* user1 tries to update status after Complete & Accepted
* a user tries to a different status number

##### Issues From Unit Testing 1 - Positive boundary on weight of package (fixed at demo), email address error where a@a is accepted.
- Fixed as of November 30.

##### Tags that contributed to this testing: v1.0, v0.09, v.0.98, v0.97, v0.96, v0.95
