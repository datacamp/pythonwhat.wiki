
    test_object(name,
                eq_condition="equal",
                do_eval=True,
                undefined_msg=None,
                incorrect_msg=None)

`test_object()` enables you to test whether a student created and correctly defined an object. 

You can use `pythonwhat` to test the value of an object after the student's code has been executed. For this, we use `test_object()`.

As explained on the [wiki homepage](https://github.com/datacamp/pythonwhat/wiki), both the student's submission as well as the solution code are executed, in separate scopes. `test_object()` looks at these environments and checks if the specified object is available in the student environment. Next, it checks whether the object in the student and solution environment correspond. In case of a failure along the way, `test_object()` will generate a meaningful feedback message, that you can override.

Suppose we have the following solution:

    *** =solution
    ```{python}
    # Create a variable x, equal to 3 * 5
    x = 15
    ```

To test this we simply use:

    *** =sct
    ```{python}
    test_object("x")
    success_msg("Great job!")
    ```

This SCT will test if the variable `x` has the same ending value in the student scope as in the solution scope. All of the following student submissions would be accepted by `test_object()`:
    
    - `x = 15`
    - `x = 12 + 3`
    - `x = 3; x += 12`

How the object `x` came about in the student's submission, does not matter: only the end result, the acutal content of `x`, matters.

`do_eval=True` by default; if you set it to to `False`, only the existence of an object `x` will be checked; its contents will not be compared to the object `x` that's in the solution code. 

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

Here, `eq_condition="equal"`, the default. It means that the dictionary the student creates, should contains both the same values and the same keys. If however, you decide to use the following sct:

    *** =sct
    ```{python}
    test_object("d", eq_condition="equivalent")
    ```

you only check on the values in the dictionary, not the keys (or names). In this option, submitting `d = {"b": 2}` will also be accepted.

Finally, like with every SCT function, you can return custom feedback using `undefined_msg` and `incorrect_msg`. The former controls the message in case the object was not defined, the latter controls the message if the object was defined but not correct when comparing to the same object in the solution scope.
