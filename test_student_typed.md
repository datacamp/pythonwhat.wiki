
    test_student_typed(text,
                       pattern=True,
                       not_typed_msg=None)

Sometimes we want to test the things that the student typed. We do this by using `test_student_typed()`. This test will compare the given text with the text in the student's code and see if we have a match. You can use regular expressions or not, that's completely up to you.

Here's an example of an exercise with `test_student_typed()`, suppose the solution looks like this:

    *** =solution
    ```{python}
    # Calculate the sum of all single digit numbers and assign the result to 's'
    s = sum(range(10))

    # Print the result to the shell
    print(s)
    ```

The following SCT tests whether the student typed `"sum(range("`:

    *** =sct
    ```{python}
    test_student_typed("sum(range(", pattern = False)
    success_msg("Great job!")
    ```

Notice that we set `pattern` to `False`, this will cause `test_student_typed()` to search for the pure string, no patterns are used. This SCT is not that robust though, it won't accept something like `sum(  range(10) )`. This is why we should always use [regular expressions](https://docs.python.org/3.5/library/re.html) in `test_student_typed`. For example:

    *** =sct
    ```{python}
    test_student_typed(/sum\s*\(\s*range\s*\(/, not_typed_msg="You didn't use `range()` inside `sum()`.")
    success_msg("Great job!")
    ```

We also used `not_typed_msg` here, which will control the feedback given to the student when `test_student_typed()` doesn't pass. Note that `success_msg()` is used here, this is the message that is shown when the SCT has passed.

Defining custom feedback will make your SCTs longer and they may be error prone (typos, etc.), but generally they will create a personalised feeling for the end user, the student. The standard generated feedback will also guide your student's to the correct answer, but the feedback will be computer generated and this may reflect on the user's experience. Whatever approach you choose, is up to you! 
