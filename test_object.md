
    test_object(name,
                eq_condition="equal",
                do_eval=True,
                undefined_msg=None,
                incorrect_msg=None)

`test_object()` enables you to test whether a student correctly defined an object.

As explained on the [wiki home](https://github.com/datacamp/pythonwhat/wiki), both the student's submission as well as the solution code are executed, in separate environments. `test_object()` looks at these environments and checks if the object specified in `name` is available in the student environment. Next, it checks whether the object in the student and solution environment correspond. In case of a failure along the way, `test_object()` will generate a meaningful feedback message that you can override.

### Example 1

Suppose we have the following solution:

    *** =solution
    ```{python}
    # Create a variable x, equal to 3 * 5
    x = 3 * 15
    ```

To test this we simply use:

    *** =sct
    ```{python}
    test_object("x")
    success_msg("Great job!")
    ```

This SCT will test if the variable `x` is defined, and has the same ending value in the student environment as in the solution environment. All of the following student submissions would be accepted by `test_object()`:
    
- `x = 15`
- `x = 12 + 3`
- `x = 3; x += 12`

How the object `x` came about in the student's submission, does not matter: only the end result, the actual content of `x`, matters.

`do_eval=True` by default; if you set it to `False`, only the existence of an object `x` will be checked; its contents will not be compared to the object `x` that's in the solution environment. 

### Example 2

The argument `eq_condition` becomes important when working with data structures that can contain names. Suppose we have the following solution:

    *** =solution
    ```{python}
    # Create the dictionary d
    d = {"a": 2}
    ```

To test this dictionary, you can use:

    *** =sct
    ```{python}
    test_object("d", eq_condition="equal")
    ```

Here, `eq_condition="equal"`, the default. It means that the dictionary the student creates, should contains both the same values and the same keys. If however, you decide to use the following SCT:

    *** =sct
    ```{python}
    test_object("d", eq_condition="equivalent")
    ```

you only check on the values in the dictionary, not the keys (or names). In this option, submitting `d = {"b": 2}` will also be accepted.

Finally, like with every SCT function, you can return custom feedback using `undefined_msg` and `incorrect_msg`. The former controls the message in case the object was not defined, the latter controls the message if the object was defined but not correct when comparing to the same object in the solution environment.

### Object equality

When you're comparing more complex objects in Python, chances are they don't have the equality operation you desire. Python objects are compared using the `==` operator, and objects can overwrite its implementation to fit the object's needs. Internally, `test_object()` uses the `==` operation to compare objects, this means you could encounter undesirable behaviour. Sometimes `==` just compares the actual object instances, and objects which are semantically alike wont be according to `test_object()`. An example can clarify:

    *** =solution
    from urllib.request import urlretrieve
    fn1 = 'https://s3.amazonaws.com/assets.datacamp.com/production/course_998/datasets/Chinook.sqlite'
    urlretrieve(fn1, 'Chinook.sqlite')

    # Import packages
    from sqlalchemy import create_engine
    import pandas as pd

    # Create engine: engine
    engine = create_engine('sqlite:///Chinook.sqlite')

    # Open engine connection
    con = engine.connect()

This is the solution of your exercise, the SCT is:

    *** =sct
    test_object("engine")
    test_object("con")

Now, if the student enters the exact same code as the solution, the SCT will still fail. How? Well if you try this out: `create_engine('sqlite:///Chinook.sqlite') == create_engine('sqlite:///Chinook.sqlite')` you will notice that it returns `False`. This means the exact same execution doesn't lead to the the exact same object (although they might be semantically equal). We can't use `test_object` like that here. We need to use a workaround:

    *** =sct
    test_object("engine", do_eval=False)
    test_function("create_engine")
    test_object("con", do_eval=False)
    test_function("engine.connect")

This will check whether the objects `engine` and `con` are declared, without checking for it's value. With `test_function()` we check whether they used the correct functions. This will not test the exact same thing as the first SCT, but it's effective 99% of the time.

A side note here, complex objects that are used a lot have an custom implementation of equality built for them in `pythonwhat`. These objects CAN be tested with a regular `test_object(...)`, without having to use `do_eval=False`. At the moment, the more complex classes that can be tested are:

- `numpy.ndarray`
- `pandas.DataFrame`
- `pandas.Series`
- `pandas.io.excel.ExcelFile`

Of course primitive classes like `str`, `int`, `list`, `dict`, ... can be tested without any problems too, as well as objects of which the class has a semantically correct implementation of the `==` operator.