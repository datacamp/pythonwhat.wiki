
    def test_operator(index=1,
                      eq_condition="equal",
                      used=None,
                      do_eval=True,
                      not_found_msg=None,
                      incorrect_op_msg=None,
                      incorrect_result_msg=None)

Suppose you want the student to do some very basic operations using the `*` and the `**` operator. You could just ask the student to do some calculations and assign the result to a variable, `result` for example, and check that variable using `test_object()`. However this won't allow you to give the student very tailored feedback. Suppose you want to check if the student uses `**` and tell him/her if he/she doesn't! `test_object()` won't allow you to check this kind of specifics as it only checks resulting objects in the end environment. Luckily, you can use another helper function, `test_operator()`.

For examle, you want your student to calculate the future value of 100 dollar after 6 years. The interest rate is given as 6% and you are using compound interest. This means the result has to be `100 * 1.06 ** 6`, so the solution code would be.
    
    *** =solution
    ```{python}
    # Calculate the future value of 100 dollar: result
    result = 100 * 1.06 ** 6
    
    # Print out the result
    print(result)
    ```

The SCT might look something like this,

    *** =sct
    ```{python}
    test_operator(index = 1)

    msg = "Assign the result of your first operation to `result`."
    test_object("result", 
                undefined_msg = msg,
                incorrect_msg = msg)

    test_function("print")
    success_msg("Great!")
    ```

You already know the helper functions `test_object()` and `test_function()` from the previous example, so I won't go into detail about them here. There's one important new helper function here, `test_operator(index = 1)`. This function will extract the first operator group from the solution environment (`100 * 1.06 ** 6`) and compare this with the first operator group in the student environment. It will compare three things:

- Did the student define enough operations
- Does the student use the same operators as the solution
- Is the result of the operation for the student the same as the one in the solution

`test_operator()` takes some additional arguments for further customisation and tailored feedback messages. For example, you can use it as follows to just check whether the student used the `**` operator in his/her first operation and give custom feedback:

    *** =sct
    ```{python}
    test_operator(index = 1, used = ["**"], do_eval = False,
                  incorrect_op_msg = "A little tip: you should use `**` to do this calculation.")

    test_object("result", 
                undefined_msg = "Assign the result of your first operation to `result`.",
                incorrect_msg = "You didn't calculate `result` correctly.")

    test_function("print")
    success_msg("Great!")
    ```
 
This SCT will be more forgiving, but the result is still checked with `test_object()` so the student will still have to calculate the correct value. This time, however, it is not checked by `test_operator()` because `do_eval = False`. `used = ["**"]` is used to tell the system to only check on the `**` operator for the first operation group. For more information on all arguments of `test_operator()`, check its documentation.
