Report
======
25 statements analysed.

Statistics by type
------------------

+---------+-------+-----------+-----------+------------+---------+
|type     |number |old number |difference |%documented |%badname |
+=========+=======+===========+===========+============+=========+
|module   |1      |NC         |NC         |100.00      |0.00     |
+---------+-------+-----------+-----------+------------+---------+
|class    |0      |NC         |NC         |0           |0        |
+---------+-------+-----------+-----------+------------+---------+
|method   |0      |NC         |NC         |0           |0        |
+---------+-------+-----------+-----------+------------+---------+
|function |1      |NC         |NC         |0.00        |0.00     |
+---------+-------+-----------+-----------+------------+---------+



External dependencies
---------------------
::

    app
      \-routes
        \-home_route (app)
        \-task_route (app)
        \-user_route (app)
    flask (app)
    flask_debugtoolbar (app)
    flask_login (app)
    flask_mongoengine (app)



Raw metrics
-----------

+----------+-------+------+---------+-----------+
|type      |number |%     |previous |difference |
+==========+=======+======+=========+===========+
|code      |29     |74.36 |NC       |NC         |
+----------+-------+------+---------+-----------+
|docstring |1      |2.56  |NC       |NC         |
+----------+-------+------+---------+-----------+
|comment   |1      |2.56  |NC       |NC         |
+----------+-------+------+---------+-----------+
|empty     |8      |20.51 |NC       |NC         |
+----------+-------+------+---------+-----------+



Duplication
-----------

+-------------------------+------+---------+-----------+
|                         |now   |previous |difference |
+=========================+======+=========+===========+
|nb duplicated lines      |0     |NC       |NC         |
+-------------------------+------+---------+-----------+
|percent duplicated lines |0.000 |NC       |NC         |
+-------------------------+------+---------+-----------+



Messages by category
--------------------

+-----------+-------+---------+-----------+
|type       |number |previous |difference |
+===========+=======+=========+===========+
|convention |6      |NC       |NC         |
+-----------+-------+---------+-----------+
|refactor   |0      |NC       |NC         |
+-----------+-------+---------+-----------+
|warning    |2      |NC       |NC         |
+-----------+-------+---------+-----------+
|error      |0      |NC       |NC         |
+-----------+-------+---------+-----------+



Messages
--------

+------------------------+------------+
|message id              |occurrences |
+========================+============+
|invalid-name            |5           |
+------------------------+------------+
|unused-variable         |1           |
+------------------------+------------+
|missing-docstring       |1           |
+------------------------+------------+
|dangerous-default-value |1           |
+------------------------+------------+



Global evaluation
-----------------
Your code has been rated at 6.80/10

dyn-160-39-143-6:BusyBee francescapolycarpe$ pylint app/models/task_model.py
No config file found, using default configuration
************* Module app.models.task_model
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
E:  6,12: Instance of 'MongoEngine' has no 'StringField' member (no-member)
E:  7,13: Instance of 'MongoEngine' has no 'StringField' member (no-member)
E:  8,14: Instance of 'MongoEngine' has no 'StringField' member (no-member)
E:  9,13: Instance of 'MongoEngine' has no 'StringField' member (no-member)
E: 10,14: Instance of 'MongoEngine' has no 'StringField' member (no-member)
E: 11,15: Instance of 'MongoEngine' has no 'StringField' member (no-member)
E: 12,13: Instance of 'MongoEngine' has no 'DecimalField' member (no-member)
E: 13,13: Instance of 'MongoEngine' has no 'IntField' member (no-member)
E: 14,20: Instance of 'MongoEngine' has no 'DecimalField' member (no-member)
E: 15,21: Instance of 'MongoEngine' has no 'StringField' member (no-member)
E: 16,20: Instance of 'MongoEngine' has no 'DecimalField' member (no-member)
E: 17,21: Instance of 'MongoEngine' has no 'StringField' member (no-member)
C: 20, 0: Invalid constant name "RequestForm" (invalid-name)


Report
======
16 statements analysed.

Statistics by type
------------------

+---------+-------+-----------+-----------+------------+---------+
|type     |number |old number |difference |%documented |%badname |
+=========+=======+===========+===========+============+=========+
|module   |1      |NC         |NC         |0.00        |0.00     |
+---------+-------+-----------+-----------+------------+---------+
|class    |1      |NC         |NC         |0.00        |0.00     |
+---------+-------+-----------+-----------+------------+---------+
|method   |0      |NC         |NC         |0           |0        |
+---------+-------+-----------+-----------+------------+---------+
|function |0      |NC         |NC         |0           |0        |
+---------+-------+-----------+-----------+------------+---------+



External dependencies
---------------------
::

    app (app.models.task_model)
    flask_mongoengine
      \-wtf (app.models.task_model)



Raw metrics
-----------

+----------+-------+------+---------+-----------+
|type      |number |%     |previous |difference |
+==========+=======+======+=========+===========+
|code      |16     |76.19 |NC       |NC         |
+----------+-------+------+---------+-----------+
|docstring |0      |0.00  |NC       |NC         |
+----------+-------+------+---------+-----------+
|comment   |0      |0.00  |NC       |NC         |
+----------+-------+------+---------+-----------+
|empty     |5      |23.81 |NC       |NC         |
+----------+-------+------+---------+-----------+



Duplication
-----------

+-------------------------+------+---------+-----------+
|                         |now   |previous |difference |
+=========================+======+=========+===========+
|nb duplicated lines      |0     |NC       |NC         |
+-------------------------+------+---------+-----------+
|percent duplicated lines |0.000 |NC       |NC         |
+-------------------------+------+---------+-----------+



Messages by category
--------------------

+-----------+-------+---------+-----------+
|type       |number |previous |difference |
+===========+=======+=========+===========+
|convention |3      |NC       |NC         |
+-----------+-------+---------+-----------+
|refactor   |0      |NC       |NC         |
+-----------+-------+---------+-----------+
|warning    |0      |NC       |NC         |
+-----------+-------+---------+-----------+
|error      |12     |NC       |NC         |
+-----------+-------+---------+-----------+



Messages
--------

+------------------+------------+
|message id        |occurrences |
+==================+============+
|no-member         |12          |
+------------------+------------+
|missing-docstring |2           |
+------------------+------------+
|invalid-name      |1           |
+------------------+------------+



Global evaluation
-----------------
Your code has been rated at -29.38/10