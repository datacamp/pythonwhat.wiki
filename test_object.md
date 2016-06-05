
    test_object(name,
                eq_condition="equal",
                do_eval=True,
                undefined_msg=None,
                incorrect_msg=None)

You can use `pythonwhat` to test the value of an object in the scope after the student's code has been executed. For this, we use `test_object()`.

This simply tests whether the object with name `name` has the same value after executing the solution code as it does after executing the student code. Suppose we have the following solution:

    *** =solution
    ```{python}
    # How much is 3 times 5, assign to result
    result = 3 * 5
    ```

To test this we simply use:

    *** =sct
    ```{python}
    test_object("result")
    success_msg("Great job!")
    ```

This SCT will test if the variable `result` has the same ending value in the student scope has it has in the solution scope. In the solution scope, `result` will be `15`, so the SCT will pass as long as `result` ends as `15` in the student scope. This code will pass:

    result = 5
    result += 5
    result + =5

Like with every SCT function, you can return custom feedback using `undefined_msg` and `incorrect_msg`. For a complete overview of the arguments and their meaning, have a look at the function documentation.