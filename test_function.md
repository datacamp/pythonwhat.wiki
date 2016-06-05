
    test_function(name,
                  index=1,
                  args=None,
                  keywords=None,
                  eq_condition="equal",
                  do_eval=True,
                  not_called_msg=None,
                  incorrect_msg=None)

Suppose we want to test whether the student used a function. We could use `test_student_typed()`, but when we specifically want to test if a function is used we can do better. In this case, use `test_function()`.

This will help you test whether a function with name `name` is used in the same way in the student environment as in the solution environment. Here's an example of an exercise with `test_function()`, suppose the solution looks like this:

    *** =solution
    ```{python}
    # This is pi
    pi = 3.141592653589793

    # Round pi to 3 digits
    r_pi = round(pi, 3)
    ```
    
The following SCT tests whether the `round()` function is used correctly:

    *** =sct
    ```{python}
    test_function("round")
    success_msg("Great job!")
    ```

This is a more robust way to test whether `round()` is used without having to deal with patterns in `test_student_typed()`. `test_function()` tests whether the student has called the function `round()` and checks whether the values of the arguments are the same as in the solution. So in this case, it tests wether `round()` is used with its first argument equal to `3.141592653589793` and the second argument equal to `3`. However, it's possible to check whether a function is used and only check specific positional arguments. For example: `test_function("round", args=[0])` will only test whether the first argument's value is `3.141592653589793`. A student's code with `round(pi, 5)` instead of `round(pi, 3)` would pass this SCT. For an explanation of all the arguments, have a look at the function documentation. `test_function()` will automatically generate some basic feedback, however for more tailored feedback you should use `not_called_msg` and `incorrect_msg`.

    *** =sct
    ```{python}
    test_function("round",
                  not_called_msg = "You did not call `round()` to round the irrational number, `pi`.",
                  incorrect_msg = "Be sure to round `pi` to `3` digits.`)
    success_msg("Great job!")
    ```