Suppose the exercise asks the student to calculate the sum of all single-digit numbers and to assign this result to `s`. This result should also be printed to the console.

The solution chunk for this exercise could look as follows:


    *** =solution
    ```{python}
    # Calculate the sum of all single digit numbers and assign the result to 's'
    s = sum(range(10))

    # Print the result to the shell
    print(s)
    ```

The following SCT can be written for this exercise:

    *** =sct
    ```{python}
    test_function("sum")
    test_object("s")
    test_function("print")
    success_msg("Great job!")
    ```

- `test_function()` tests whether the student has called the function `sum()` and `print()` with the correct arguments. `pythonwhat` parses the entire student's submission to see whether the functions were called in a similar fashion. The actual value of the arguments is checked: `sum([0,1,2,3,4,5,6,7,8,9])` would also be accepted, for example. There are many arguments you can specify for `test_function()`; check the in-package documentation.
- `test_object()` here tests whether the resulting object `s` is defined by the student, and whether its value corresponds to the value `s` in the solution environment.
- Finally, `success_msg()` specifies the success message that has to be displayed in case the student solved the exercise correctly.

This SCT will correctly grade the student's code and generates some basic feedback. However, in a lot of cases you want to show the student some custom, tailored feedback. In this case you can use some extra built-in arguments for the helper functions:

    ```{python}
    test_function("sum", 
                  not_called_msg = "Don't forget to call `sum()` to calculate what's instructed!",
                  incorrect_msg = "Pass the correct argument to `sum()` in order to calculate what's asked for.")

    msg = "Don't forget to assign the correct value you calculated with `sum()` to `s`."
    test_object("s", 
                undefined_msg = msg,
                incorrect_msg = msg)

    msg = "Print out the resulting object, `s`!"
    test_function("print",
                  not_called_msg = msg,
                  incorrect_msg = msg)
    success_msg("Great job!")
    ```

Defining custom feedback will make your SCTs longer and they may be error prone (typos, etc.), but generally they will create a personalised feeling for the end user, the student. The standard generated feedback will also guide your student's to the correct answer, but the feedback will be computer generated and this may reflect on the user's experience. Whatever approach you choose, is up to you! 
