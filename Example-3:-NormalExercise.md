In some exercises, you want your students to code a for loop and you want to check whether it behaves correctly. So what to do now? Luckily, there's a helper function for that as well. Suppose you want the student to implement an algorithm that calculates fibonacci's row (until `n = 20`) using a simple for loop. The solution could look like this:
    ```{python}
    # Initialise the row
    fib = [0, 1]

    # Update the row correctly each loop
    for n in range(2, 20):
        fib[n] = fib[n-2] + fib[n+1]
   ```

The SCT could look like this:

    ```{python}
    msg = "You have to iterate over `range(2, 20)`"
    test_for_loop(index = 1,
                  for_iter = lambda msg=msg: test_function("range", 
                                                          undefined_msg = msg, 
                                                          incorrect_msg = msg))

    msg = "Make sure your row, `fib`, updates correctly"
    test_for_loop(index = 1,
                  body = lambda msg=msg: test_object_after_expression("fib",
                                                                      extra_vars = { "fib": [0, 1, 1, 2] },
                                                                      context_vals = [4],
                                                                      undefined_msg = msg,
                                                                      incorrect_msg = msg))
    ```

Of course