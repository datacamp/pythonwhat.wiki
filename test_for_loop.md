
    test_for_loop(index=1,
                  for_iter=None,
                  body=None,
                  orelse=None,
                  expand_message=True)

In some exercises, you want your students to code a for loop and you want to check whether it behaves correctly. So what to do now? Luckily, there's function for that as well. Suppose you want the student to implement an algorithm that calculates fibonacci's row (until `n = 20`) using a simple for loop. The solution could look like this:

    *** =solution
    ```{python}
    # Initialise the row
    fib = [0, 1]

    # Update the row correctly each loop
    for n in range(2, 20):
        fib.append(fib[n-2] + fib[n-1])
    ```

The SCT could look like this:
    
    *** =sct
    ```{python}
    # We're testing the SAME for loop with two different test_for_loop() funtion
    # It CAN also be done in the same test_for_loop(), but I find this cleaner

    msg = "You have to iterate over `range(2, 20)`"
    test_for_loop(index = 1,
                  for_iter = lambda msg=msg: test_function("range", 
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
                  body = test_for_body)
    ```

This SCT consists of two parts, note that for both of the `test_for_loops()`, `index = 1`. This means they BOTH test the same `for` loop, writing it like this just makes it more readable. It could perfectly be written in one `test_for_loop()`.

- The first `test_for_loop()` tests if the loop with index 1 loops over the correct range. It uses:

  - `index = 1`: we want to test the first `for` loop
  - `for_iter = ...`: represents the test(s) that have to be run on the sequence part of the loop. In this case a `lambda` function which holds one `test_function()` is passed. The sequence part of the first loop of the student's code is extracted, and compared with the same part in the solution code (`range(2,20)`) with a `test_function("range", ...)`.

- The second `test_for_loop` tests if the loop with index 1 updates `fib` correctly. It uses:

  - `index = 1`: we want to test the first `for` loop
  - `body = ...`: represents the test(s) that have to be run on the body of the loop. In this case a defined function, `test_for_body`, is passed. 
If you have a look at the definition of this function, you see that it runs a `test_object_after_expression()` function. This function will test an object after the active expression is run in the student and solution environment. In this case it will check if `fib` is updated the same in the student and solution environment after one loop through the body of the `for`. Two important arguments for `test_object_after_expression()` are:
     
     - `extra_env = { "fib": [0, 1, 1, 2] }`: when running the body of the for loop, the environments will be updated with this extra environment. In this case this means that before the body is ran, `fib` will be initialised to `[0, 1, 1, 2]`. 
     - `context_vals = [4]`: this argument contains the values of the loop's variable. In the solution code, for example, there will be one: `n`. This means that `n` will be initialised to `4` in the solution environment when the body of the for loop is run. We could name `n` anything we want in the student environment, as long as the functionality remains the same.

You may have noticed that the helper functions that are used within `test_for_loop()` contain feedback messages as well. When they are used within a `test_for_loop()`, these messages will automatically be extended with "in the ___ of the `for` loop on line ___.". To avoid this extension, you could set the option `expand_message = False` in `test_for_loop()`.

For more information, also check the package documentation.