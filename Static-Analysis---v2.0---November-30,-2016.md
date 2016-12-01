## app/routes/user_route.py

No config file found, using default configuration
************* Module app.routes.user_route
C: 26, 0: Unnecessary parens after 'if' keyword (superfluous-parens)
C: 31, 0: Unnecessary parens after 'if' keyword (superfluous-parens)
C: 74, 0: Exactly one space required after comma
        tasks = Request.objects(db.Q(author=username,status=3) | db.Q(runner=username,status=3))
                                                    ^ (bad-whitespace)
C: 74, 0: Exactly one space required after comma
        tasks = Request.objects(db.Q(author=username,status=3) | db.Q(runner=username,status=3))
                                                                                     ^ (bad-whitespace)
C: 75, 0: Exactly one space required after comma
        num_ran = len(Request.objects(runner=username,status=3))
                                                     ^ (bad-whitespace)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Invalid constant name "user" (invalid-name)
E: 14,12: Class 'User' has no 'objects' member (no-member)
C: 19, 0: Missing function docstring (missing-docstring)
E: 26,19: Class 'User' has no 'objects' member (no-member)
E: 29,19: Class 'User' has no 'DoesNotExist' member (no-member)
E: 31,24: Class 'User' has no 'objects' member (no-member)
E: 34,23: Class 'User' has no 'DoesNotExist' member (no-member)
W: 40,16: Unused variable 'field' (unused-variable)
W: 50,12: Redefining name 'user' from outer scope (line 8) (redefined-outer-name)
W: 55,16: Redefining built-in 'next' (redefined-builtin)
C: 46, 0: Missing function docstring (missing-docstring)
E: 50,19: Class 'User' has no 'objects' member (no-member)
E: 58,15: Class 'User' has no 'DoesNotExist' member (no-member)
C: 64, 0: Missing function docstring (missing-docstring)
W: 73, 8: Redefining name 'user' from outer scope (line 8) (redefined-outer-name)
C: 71, 0: Missing function docstring (missing-docstring)
E: 73,15: Class 'User' has no 'objects' member (no-member)
E: 74,16: Class 'Request' has no 'objects' member (no-member)
E: 74,32: Instance of 'MongoEngine' has no 'Q' member (no-member)
E: 74,65: Instance of 'MongoEngine' has no 'Q' member (no-member)
E: 75,22: Class 'Request' has no 'objects' member (no-member)
W:  1, 0: Unused current_app imported from flask (unused-import)
C:  5, 0: Imports from package app are not grouped (ungrouped-imports)


Report
======
58 statements analysed.

Statistics by type
------------------

+---------+-------+-----------+-----------+------------+---------+
|type     |number |old number |difference |%documented |%badname |
+=========+=======+===========+===========+============+=========+
|module   |1      |1          |=          |0.00        |0.00     |
+---------+-------+-----------+-----------+------------+---------+
|class    |0      |0          |=          |0           |0        |
+---------+-------+-----------+-----------+------------+---------+
|method   |0      |0          |=          |0           |0        |
+---------+-------+-----------+-----------+------------+---------+
|function |5      |5          |=          |20.00       |0.00     |
+---------+-------+-----------+-----------+------------+---------+



External dependencies
---------------------
::

    app 
      \-models 
        \-task_model (app.routes.user_route)
        \-user_model (app.routes.user_route)
    flask (app.routes.user_route)
    werkzeug 
      \-security (app.routes.user_route)



Raw metrics
-----------

+----------+-------+------+---------+-----------+
|type      |number |%     |previous |difference |
+==========+=======+======+=========+===========+
|code      |66     |83.54 |66       |=          |
+----------+-------+------+---------+-----------+
|docstring |1      |1.27  |1        |=          |
+----------+-------+------+---------+-----------+
|comment   |0      |0.00  |0        |=          |
+----------+-------+------+---------+-----------+
|empty     |12     |15.19 |12       |=          |
+----------+-------+------+---------+-----------+



Duplication
-----------

+-------------------------+------+---------+-----------+
|                         |now   |previous |difference |
+=========================+======+=========+===========+
|nb duplicated lines      |0     |0        |=          |
+-------------------------+------+---------+-----------+
|percent duplicated lines |0.000 |0.000    |=          |
+-------------------------+------+---------+-----------+



Messages by category
--------------------

+-----------+-------+---------+-----------+
|type       |number |previous |difference |
+===========+=======+=========+===========+
|convention |12     |12       |=          |
+-----------+-------+---------+-----------+
|refactor   |0      |0        |=          |
+-----------+-------+---------+-----------+
|warning    |5      |5        |=          |
+-----------+-------+---------+-----------+
|error      |12     |12       |=          |
+-----------+-------+---------+-----------+



Messages
--------

+---------------------+------------+
|message id           |occurrences |
+=====================+============+
|no-member            |12          |
+---------------------+------------+
|missing-docstring    |5           |
+---------------------+------------+
|bad-whitespace       |3           |
+---------------------+------------+
|superfluous-parens   |2           |
+---------------------+------------+
|redefined-outer-name |2           |
+---------------------+------------+
|unused-variable      |1           |
+---------------------+------------+
|unused-import        |1           |
+---------------------+------------+
|ungrouped-imports    |1           |
+---------------------+------------+
|redefined-builtin    |1           |
+---------------------+------------+
|invalid-name         |1           |
+---------------------+------------+



Global evaluation
-----------------
Your code has been rated at -3.28/10 (previous run: -3.28/10, +0.00)