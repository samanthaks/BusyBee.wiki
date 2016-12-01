NOTE

After researching on the internet, we discovered that errors such as “Class ‘Request’ has no 'objects' member” were caused by how pylint checks the code, as it is not actually run. We used another static analysis tool previously, pyflakes, but there was only the occasional unused variable. 
“pylint app/routes/task_route.py --ignored-classes=Request” proved to be more useful than “pylint app/routes/task_route.py”

***

### app/models/user_model.py
fixed: added docstrings


### app/models/task_model.py
fixed: added docstrings


### app/routes/home_route.py
fixed: added docstrings


### app/routes/user_route.py
fixed: added docstrings, removed bad whitespace, removed unused import, removed unused variable, removed unnecessary parentheses, adjusted ungroup import, adjusted variable names to remove - Redefining name 'user' from outer scope, removed redefining built ins 


### app/routes/task_route.py
fixed: added docstrings, removed bad whitespace, removed unused import, created task_id to prevent Redefining built-in 'id'


### app/__init__.py
fixed: added docstrings, did not change variable names or format as this was necessary to get testing to work.


### tests.py
fixed: added docstrings, removed trailing whitespace, added final newline, removed unnecessary parentheses, remove unused inputs