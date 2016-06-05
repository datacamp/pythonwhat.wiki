
    test_if_else(index=1,
                 test=None,
                 body=None,
                 orelse=None,
                 expand_message=True)

You want to test an `if ... else ...` construct, in this case you'll want to use `test_if_else()`. This helper function will let you do distinct SCT tests on each part of the `if` statement. To pass a test to do on these distinct parts of the `if` construct, you will have to use `lambda` functions in Python, or define a function which holds all the tests. This will get more clear in the example, but first things first: an `if` statement exists of 3 parts: 

- The condition test: `test`. For example `a < 5`. The test for this is given int he `test` argument of `test_if_else()`.
- The body of the `if` statement, what's done if the condition test passes. The test on this is given in the `body` argument.
- The else part, which is tested with the `orelse` argument.

Say you want the student to program something like this,

    *** =solution
    ```{python}
    # a is set to 5
    a = 5

    # If a < 5, print out "It's small", else print out "It's big"
    if a < 5:
      print("It's small")
    else:
      print("It's big")
    ```

You'll need to use `test_if_else()` as follows,

    *** =sct
    ```{python}
    def sct_on_condition_test():
      test_expression_result({"a": 4})
      test_expression_result({"a": 5})
      test_expression_result({"a": 6})

    test_if_else(index = 1,
                 test = sct_on_condition_test,
                 body = lambda: test_function("print")
                 orelse = lambda: test_function("print"))
    ```

- First, let's talk about the `test = ...` part: in `test_if_else`, you pass a custom defined function, `sct_on_condition_test` to the `test` argument. This part of the SCT is used to test the condition test of that `if` statement, `a < 5` in the solution. In this custom defined function, `sct_on_condition_test()` you see that we wrote 3 helper functions: `test_expression_result({"a": ...})`. Since this custom defined function is passed to the `test` argument in `test_if_else`, these 3 `test_expression_result()` functions in its definition are executed on the condition test part of the `if` statement: `a < 5` in the solution. The function `test_expression_result()` will check whether executing expression in this condition test, `a < 5`, with inputs `{"a": 4}`, `{"a": 5}` and `{"a": 6}` will have the same result in the student code as it has in the solution code. In this case, `a < 5` with `{"a": 4}` results in `4 < 5` so the result will be `True` in the solution code. If the condition test is not `a < 5` in the student code, but `a < 3`, the result with `{"a": 4}` will be `4 < 3` in the student code, and this will result in `False`. This means the SCT would fail and the system knows the condition test of the first `if` statement is not equivalent in the student and solution code.

- Now let's talk about the `body = ...` and `orelse  = ...` parts. These are the tests that are ran on the body of the `if` statement and the body after the `else` part of the `if` statement, respectively. If we only have to check one helper SCT function on a part of the if statement, we can use a lambda function instead of a custom defined function (this is less verbose). In our case, we only check whether the `print()` function is used with the correct argument in the `body` and `else` parts of the `if` statement.

For more information on the `test_if_else()` arguments or on more functions like `test_expression_result()`, you can use the package documentation which is pretty complete about it.