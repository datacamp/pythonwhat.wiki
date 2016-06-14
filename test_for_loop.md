
    test_for_loop(index=1,
                  for_iter=None,
                  body=None,
                  orelse=None,
                  expand_message=True)

As the name suggesets, you can use `test_for_loop()` to test if a for loop was properly coded. Similar to how `test_if_else()` and `test_while_loop()` works, `test_for_loop()` parses the for loop in the student's submission and breaks it up into its composing parts. Next, it also parses the for loop in the solution solution, and compares the parts between student submission and solution. It does this through sub-SCTs that you specify in `cond_test` and `expr_test`.

### Example 1

Suppose you want the student to implement an algorithm that calculates fibonacci's row (until `n = 20`) using a simple for loop. The solution could look like this:

    *** =solution
    ```{python}
    # Initialise the row
    fib = [0, 1]

    # Update the row correctly each loop
    for n in range(2, 20):
        fib.append(fib[n-2] + fib[n-1])
    ```

An SCT to accompany this exercise could be the following:
    
    *** =sct
    ```{python}
    def test_for_iter():
        "You have to iterate over `range(2, 20)`"
        test_function("range", 
                      not_called_msg = msg, 
                      incorrect_msg = msg))

    def test_for_body():
        msg = "Make sure your row, `fib`, updates correctly"
        test_object_after_expression("fib",
                                     extra_env = { "fib": [0, 1, 1, 2] },
                                     context_vals = [4],
                                     undefined_msg = msg,
                                     incorrect_msg = msg)
    test_for_loop(index = 1,
                  for_iter = test_for_iter.
                  body = test_for_body)
    ```


Notice that two self-defined functions, `test_for_iter()` and `test_for_body()` are used to specify the sub-SCTs for the different parts in the `for` loop. With `index = 1`, you tell `pythonwhat` that you want to check the first `for` loop you find in the student submission with the first `for` loop in the solution. 


The `for_iter` part of `test_for_loop()` tests whether the loop with index 1 loops over the correct range. The tests in this sub-SCT are run on the sequence part of the loop. In this case a single function, `test_function()` is used. The sequence part of the first loop of the student's code is extracted, and compared with the same part in the solution code (`range(2,20)`)`.

The `body` part of `test_for_loop()` tests whether `fib` is updated correctly. The tests in this sub-SCT are run on the body of the loop. The `test_object_after_expression()`. This function will test an object after the active expression is run in the student and solution environment. In this case it will check if `fib` is updated the same in the student and solution environment after one loop through the body of the `for`. Two important arguments for `test_object_after_expression()` are:
     
- `extra_env = { "fib": [0, 1, 1, 2] }`: when running the body of the for loop, the environments will be updated with this extra environment. In this case this means that before the body is ran, `fib` will be initialised to `[0, 1, 1, 2]`. 
- `context_vals = [4]`: this argument contains the values of the loop's variable. In the solution code, for example, there will be one: `n`. This means that `n` will be initialised to `4` in the solution environment when the body of the for loop is run. We could name `n` anything we want in the student environment, as long as the functionality remains the same.

You may have noticed that the helper functions that are used within `test_for_loop()` contain feedback messages as well. When they are used within a `test_for_loop()`, these messages will automatically be extended with "in the ___ of the `for` loop on line ___.". To avoid this extension, you could set the option `expand_message = False` in `test_for_loop()`.
