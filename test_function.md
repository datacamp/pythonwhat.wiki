
    test_function(name,
                  index=1,
                  args=None,
                  keywords=None,
                  eq_condition="equal",
                  do_eval=True,
                  not_called_msg=None,
                  incorrect_msg=None)

`test_function()` enables you to test whether the student called a function correctly. The function first tests if the specified function is actually called by the student, and then compares the call with calls of the function in the solution code. Next, it can compare the parameters passed to these functions. Because `test_function()` also uses the student and solution scope, this can be done in a very concise way.

### Example 1

Suppose you want the student to call the `round()` function on pi, as follows:

    *** =solution
    ```{python}
    # This is pi
    pi = 3.14159

    # Round pi to 3 digits
    r_pi = round(pi, 3)
    ```
    
The following SCT tests whether the `round()` function is used correctly:

    *** =sct
    ```{python}
    test_function("round")
    success_msg("Great job!")
    ```

This is a very robust way to test whether `round()` is used, much more robust when comparing to `test_student_typed()`. `test_function()` tests whether the student has called the function `round()` and checks whether the values of the arguments are the same as in the solution. So in this case, it tests wether `round()` is used with its first argument equal to `3.14159` and the second argument equal to `3`. `test_function()` figures out the values of these arguments from the solution code and the solution scope that corresponds with it. The above SCT would accept all of the following student submissions:

- `round(3.14159, 3)`
- `pi = 3.14159; dig = 3; round(pi, dig)`
- `int_part = 3; dec_part = 0.14159; round(int_part + dec_part, 3)`

By default, `test_function()` tests all arguments that are specified in the solution code. It is also possible to check whether a function is used and only check specific positional arguments. For example,

    *** =sct
    ```{python}
    test_function("round", args=[0])
    success_msg("Great job!")
    ```

will only test whether the first argument's value is `3.14159`. A student submission that is `round(pi, 5)` would also pass this SCT. 

`test_function()` will automatically generate meaningful feedback, but you can also override these messages with `not_called_msg` and `incorrect_msg`. The former controls the message that is thrown if the student didn't call the specified function in the first place. The latter is thrown if the student did not correctly set the arguments in the function call:

    *** =sct
    ```{python}
    test_function("round",
                  not_called_msg = "You did not call `round()` to round the irrational number, `pi`.",
                  incorrect_msg = "Be sure to round `pi` to `3` digits.`)
    success_msg("Great job!")
    ```

With `do_eval`, you can control whether or not to actually check the values that were passed as parameters. Say you only want to check that the function `round()` was called with the arguments `number` and `ndigits`, but you don't care about how these arguments were specified:

    *** =sct
    ```{python}
    test_function("round", do_eval=False)
    success_msg("Great job!")
    ```

### Example 2: Multiple function calls

`index`, which is 1 by default, becomes important when there are several calls of the same function. Suppose that your exercise requires the student to call the `round()` function twice: once on `pi` and once on `e`, Euler's number. A possible solution could be the following:

    *** =solution
    ```{python}
    # Call round on pi
    round(3.14159, 3)

    # Call round on e
    round(2.71828, 3)
    ```

To test both these function calls, you'll need the following SCT:

    *** =sct
    ```{python}
    test_function("round", index=1)
    test_function("round", index=2)
    success_msg("Two in a row, great!")
    ```

The first `test_function()` call, where `index=1`, checks the solution code for the first function call of `round()`, finds it - `round(3.14159, 3)` - and then goes to look through the student code to find a function call of `round()` that matches the arguments. It is perfectly possible that there are 5 function calls of `round()` in the student's submission, and that only the fourth call matches the requirements for `test_function()`. As soon as a function call is found in the student code that passes all tests, `pythonwhat` heads over to the second `test_function()` call, where `index=2`. The same thing happens: the second call of `round()` is found from the solution code, and a match is sought for in the student code. This time, however, the function call that was matched before is now 'blacklisted'; it is not possible that the same function call in the student code causes both `test_function()` calls to pass. 

This means that all of the following student submissions would be accepted:

  - `round(3.14159, 3); round(2.71828, 3)`
  - `round(2.71828, 3); round(3.14159, 3)`
  - `round(3.14159, 3); round(123.456); round(2.71828, 3)`
  - `round(2.71828, 3); round(123.456); round(3.14159, 3)`

Of course, you can also specify all other arguments to customize your test, such as `do_eval`, `args`, `not_called_msg` and `incorrect_msg`.

### Function calls in packages

If you're testing whether function calls of particular packages are used correctly, you should always refer to these functions with their 'full name'. Suppose you want to test whether the function `show` of `matplotlib.pyplot` was used correctly, you should use

    *** =sct
    ```{python}
    test_function("matplotlib.pyplot.show")
    ```
