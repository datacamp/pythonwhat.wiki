
    test_output_contains(text,
                         pattern=True,
                         no_output_msg=None)

We can test the output of the student contains with `test_output_contains()`. This function will compare the given text with the text in the student's output and see if we have a match. You can use regular expressions or not, that's completely up to you.

Here's an example of an exercise with `test_student_typed()`, suppose the solution looks like this:

    *** =solution
    ```{python}
    # Print the "This is some ... stuff" to the shell
    print("This is some weird stuff")
    ```

The following SCT tests whether the student outputs `This is some weird stuff`:

    *** =sct
    ```{python}
    test_output_contains("This is some weird stuff", pattern = False)
    success_msg("Great job!")
    ```

Notice that we set `pattern` to `False`, this will cause `test_output_contains()` to search for the pure string, no patterns are used. This SCT is not that robust though, it won't accept some output like `This is some cool stuff`. If we want to check for patterns in the output, we should always use [regular expressions](https://docs.python.org/3.5/library/re.html) in `test_output_contains`. For example:

    *** =sct
    ```{python}
    test_output_contains(/This is some \w* stuff/, no_output_msg = "Print out `This is some ... stuff` to the output, fill in `...` with a word you like.")
    success_msg("Great job!")
    ```

We also used `no_output_msg` here, which will control the feedback given to the student when `test_output_contains()` doesn't pass.
