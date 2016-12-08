
### Before Changes:  
Build with Travis:
[https://travis-ci.org/samanthaks/BusyBee#L642](https://travis-ci.org/samanthaks/BusyBee#L642)

Branch Coverage Report: 
[https://coveralls.io/jobs/20892018](https://coveralls.io/jobs/20892018)  

Note: for branch coverage, we had to use the flag --ignore-errors because the command kept failing due to the /templates folder and not being able to omit it. 


---- 
### Fixes & Changes:  
Build with Travis: [https://travis-ci.org/samanthaks/BusyBee/builds/182182549](https://travis-ci.org/samanthaks/BusyBee/builds/182182549)  
located in /coverage_html

Branch Coverage Report (And Current Coverage): [![Coverage Status](https://coveralls.io/repos/github/samanthaks/BusyBee/badge.svg?branch=master)](https://coveralls.io/github/samanthaks/BusyBee?branch=master)  
[https://coveralls.io/github/samanthaks/BusyBee](https://coveralls.io/github/samanthaks/BusyBee)  
<br><br>
**app/models/user_model.py**:  
- removed unused code  
<br><br>

**app/models/user_route.py**:  
- removed unused code
- added tests for 
    - "not logged in profile view"
    - "incorrect email format"
<br><br>

**app/models/task_route.py**:  
- altered rating-comment logic  
- added tests for: 
    - "invalid delete when logged out" 
    - "attempt to view deleted task" 
    - "not logged in review attempt"
    - "attempt to review deleted task"
    - "author leaves correct review"
    - "author tries to leave duplicate review"  
- extended tests for:
    - "author tries to leave a review of himself"
    - "runner tries to leave a review of himself"
    - "runner leaves correct review" 
    - "runner tries to leave duplicate review" -