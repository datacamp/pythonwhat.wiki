# pythonwhat

`pythonwhat` is a Python package that can help you write submission correctness tests (or SCTs) for interactive Python exercises on DataCamp. It allows you to easily compare parts in the solution code with parts that the student submits. Most functions in `pythonwhat` will allow you to define feedback for specific errors which the student has made, or will automatically generate a meaningful feedback message. A complete SCT for an interactive Python exercise should consist of a group of `pythonwhat` functions that will lead the student toward a correct submission with tailored feedback messages.

`pythonwhat` is heavily inspired on [`testwhat`](https://github.com/datacamp/testwhat), an R package with functions to create SCTs for interactive exercises on DataCamp.

Writing SCTs, for which `pythonwhat` is built, is only one part of creating DataCamp exercises. For general documentation on creating Python courses on DataCamp, visit the [Teach Documentation](www.datacamp.com/teach/documentation).

# How does it work?

When a student starts an exercise on DataCamp, a Python session is started and the `pre_exercise_code` (PEC) is run. This code, that the author specifies, initializes the Python workspace with data, loads relevant packages etc, such that students can start coding the essence of the topics treated. Next, a separate solution environment is created, in which the same PEC and actual solution code, also coded by the author, is executed.

When a student submits an answer, his or her submission is executed and the output is shown in the IPython Shell. Next, the correctness of the submission is checked and meaningful feedback is generated. There are several resources that `pythonwhat` uses to accomplish this:

- The student submission as text, to e.g. figure out which functions have been called.
- The solution code as text, to e.g. figure out whether the student called a particular function in the same way as it is called in the solution.
- The student environment, to e.g. figure out whether a certain object was created.
- The solution environment, to e.g. figure out whether an object that the student created corresponds to the object that was created by the solutoin.
- The output that's generated when executing the student code, to e.g. figure out if the student printed out something.

These resources are held in a `State` object inside `pythonwhat` and are initialized each time the student hits Submit Answer (through the `test_exercise()` function). 

`pythonwhat` features a variety of functions to test these resources in different ways. Examples of these functions are `test_object()`, `test_function()` and `test_output_contains()`. Basically, your SCT is a Python script with calls of these test functions, that are executed one after the other.

If, during execution of the SCT, a test functions notices a mistake, the appropriate feedback (automatically generated, or specified by the author) will be generated and presented to the student. If all test functions pass, a success message is presented to the student (this success message can be specified with the `success_msg()` function).

The fact that `pythonwhat` can use the solution code and the environment it produces, makes writing SCTs easy, powerful and less error-prone. 

Example 1: Instead of testing whether an object `x` equals 3, you can simply use 

```python
test_object("x")
```

in your SCT. `pythonwhat` will automatically compare the value of `x` in the student environment with `x` in the solution environment. 

Example 2: Suppose you want to test whether the function `pow()` was called correctly. If you use

```python
test_function("pow")
```

in your SCT, `pythonwhat` will look for the function calls of `pow` in both student and solution code, extract their arguments and parameter values and compare them, generating meaningful feedback messages along the way.

# Overview

This wiki goes over every test function that `pythonwhat` features, explaining all arguments and covering different use cases. They will give you an idea of how, why and when to use them.

- Multiple choice exercises: [`test_mc()`](https://github.com/datacamp/pythonwhat/wiki#test_mc)
- What student typed: [`test_student_typed()`](https://github.com/datacamp/pythonwhat/wiki#test_student_typed)
- Which output is generated: [`test_output_contains()`](https://github.com/datacamp/pythonwhat/wiki#test_output_contains)
- Value of object in ending scope: [`test_object()`](https://github.com/datacamp/pythonwhat/wiki#test_object)
- Usage of function: [`test_function()`](https://github.com/datacamp/pythonwhat/wiki#test_function)
- Usage of operators: [`test_operator()`](https://github.com/datacamp/pythonwhat/wiki#test_operator)
- If ... else ... constructs: [`test_if_else()`](https://github.com/datacamp/pythonwhat/wiki#test_if_else)
- For loops: [`test_for_loop()`](https://github.com/datacamp/pythonwhat/wiki#test_for_loop)
- While loops: [`test_while_loop()`](https://github.com/datacamp/pythonwhat/wiki#test_while_loop)
- Context managers, the with statement: [`test_with()`](https://github.com/datacamp/pythonwhat/wiki#test_with)

These functions are also all documented inside the `pythonwhat` source code itself. Follow the steps in the README of this repository to generate a PDF version of the documentation.

For more full examples of SCTs for Python exercises on DataCamp, check out the [source files of the introduction to Python course](http://www.github.com/datacamp/courses-intro-to-python). In the `chapterX.md` files there, you can can see the SCTs that have been written for several exercises (in the `*** =sct` chunks).

## `test_mc()`

    test_mc(correct,
            msgs)

Multiple choice exercises are straightforward to test. Use `test_mc()` to provide tailored feedback for both incorrect as correct submission. Below is the code for a multiple choice exercise example, with an SCT that uses `test_mc`:

    --- type:MultipleChoiceExercise xp:50 skills:1
    ## Multiple Choice Exercise Title
    
    Who is the author of the Python programming language?
    
    *** =instructions
    - Roy Co
    - Ronald McDonald
    - Guido van Rossum
    
    *** =hint
    Use wikipedia!
    
    *** =sct
    ```{python}
    test_mc(correct = 3, 
            msgs = ["That's someone who makes soups.",
                    "That's a clown who likes burgers.",
                    "Correct!"])
    ```

The first argument of `test_mc()`, `correct`, should be the number of the correct answer in the list. The `msgs` argument should be a list of strings with a length equal to the number of possible options. It is encouraged to provide feedback messages that are informative and tailored to the content. Make sure to correctly order the feedback message such that it corresponds to the possible answers that are listed in the instructions tab. Notice here that you have to specify the success message together with the feedback message in case of an incorrect option.

## `test_student_typed()`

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

## `test_output_contains()`

    test_output_contains(text,
                         pattern=True,
                         no_output_msg=None)

We can test the output of the student contains by using `test_output_contains()`. This test will compare the given text with the text in the student's output and see if we have a match. You can use regular expressions or not, that's completely up to you.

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

## `test_object()`

test_object(name,
            eq_condition="equal",
            do_eval=True,
            undefined_msg=None,
            incorrect_msg=None)

You can use `pythonwhat` to test the value of an object in the scope after the student's code has been executed. For this, we use `test_object()`.

This simply tests whether the object with name `name` has the same value after executing the solution code as it does after executing the student code. Suppose we have the following solution:

    *** =solution
    ```{python}
    # How much is 3 times 5, assign to result
    result = 3 * 5
    ```

To test this we simply use:

    *** =sct
    ```{python}
    test_object("result")
    success_msg("Great job!")
    ```

This SCT will test if the variable `result` has the same ending value in the student scope has it has in the solution scope. In the solution scope, `result` will be `15`, so the SCT will pass as long as `result` ends as `15` in the student scope. This code will pass:

    result = 5
    result += 5
    result + =5

Like with every SCT function, you can return custom feedback using `undefined_msg` and `incorrect_msg`. For a complete overview of the arguments and their meaning, have a look at the function documentation.

## `test_function()`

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

## `test_operator()`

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

## `test_if_else()`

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

## `test_for_loop()`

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

## `test_while_loop()`

    test_while_loop(index=1,
                    test=None,
                    body=None,
                    orelse=None,
                    expand_message=True)

Since a lot of the logic of `test_if_else()` and `test_for_loop()` can be applied to `test_while_loop()`, we will just give an example here. For more info see the wiki on `test_if_else()` and `test_for_loop()`, or the documentation of `test_while_loop()`.

    *** =solution
    ```{python}
    a = 10
    while a > 5:
      print("%s is bigger than 5" % a)
      a -= 1
    ```

    *** =sct
    ```{python}
    def sct_on_condition_test():
      test_expression_result({"a": 4})
      test_expression_result({"a": 5})
      test_expression_result({"a": 6})

    test_while_loop(index = 1,
                    test = sct_on_condition_test,
                    body = lambda: test_expression_output({"a":4}))    
    ```
## `test_function_definition()`

    def test_function_definition(name,
                                 arg_names=True,
                                 arg_defaults=True,
                                 body=None,
                                 results=None,
                                 outputs=None,
                                 not_called_msg=None,
                                 nb_args_msg=None,
                                 arg_names_msg=None,
                                 arg_defaults_msg=None,
                                 wrong_result_msg=None,
                                 wrong_output_msg=None,
                                 expand_message=True):

Sometimes you'll want the student to write his/her own function. In this case you can use `test_function_definition()`. The helper function allows you to test four things:

  1. The argument names of the function (including if the correct defaults are used)
  2. The body of the functions (does it output correctly, are the correct functions used)
  3. The return value with a certain input
  4. The output value with a certain input 

Say you want a student to write a very basic function to set numbers in a base from 1 up until 9 to a decimal. To not overcomplicate things you just ask them to implement the basic functionality, they don't have to catch exceptions yet. The code could look something like,

    *** =solution
    ```{python}
    def to_decimal(number, base = 2):
        print("Converting %d from base %s to base 10" % (number, base))
        number_str = str(number)
        number_range = range(len(number_str))
        multipliers = [base ** ((len(number_str) - 1) - i) for i in number_range]
        decimal = sum([int(number_str[i]) * multipliers[i] for i in number_range])
        return decimal
    ```

You could test the function like this,

    *** =sct
    ```{python}
    # All of the following test_function_definition() functions are done on the same
    # function definition.

    # Test the function, see that the defaults of the arguments are the same.
    # For this function, we don't care about the argument names of the function. 
    # Note: generally, we DO care about the names of the arguments, since they can
    # be used as keywords. arg_defaults and arg_names will be set to True by default.

    test_function_definition("to_decimal", arg_defaults = True, arg_names = False)

    # Here, a feedback message will be generated. You can overwrite this feedback
    # message by using:
    # test_function_definition("to_decimal", arg_defaults = True, arg_names = False,
    #     arg_defaults_msg = "Use the correct default argument values!")
    # In the following tests, I'll always use the standard feedback messages, remember they
    # can almost always be overwritten.

    # We want to test whether the function returns the correct things with certain inputs.
    
    test_function_definition("to_decimal", arg_names = False, arg_defaults = False, # Already tested this
        results = [
            (1001101, 2),
            (1212357, 8)]
    )

    # This will run to_decimal(1001101, 2) and to_decimal(1212357, 8) in student and solution
    # environment, and match the results. If they don't match, a feedback message will be generated.
    # Note: here we've set arg_defaults to False, because we already tested this in the first
    # test_function_definition.

    # We want to test the output of the function with certain inputs.

    test_function_definition("to_decimal", arg_names = False, arg_defaults = False, # Already tested this
        outputs = [
            (1234, 6),
            (8888888, 9)]
    )

    # This will run to_decimal(1234, 6) and to_decimal(8888888, 9) in solution and student
    # environment and compare their printed output.

    # Finally, we might want them to use a certain function. For this we can do tests specifically
    # on the body of the function. Remember you can use lambda functions or custom functions for this
    # (also see wiki about test_if_else(), test_for_loop() and test_while_loop().

    test_function_definition("to_decimal", arg_names = False, arg_defaults = False, # Already tested this 
        body = lambda: test_function("sum", args = [], incorrect_msg = "you should use the `sum()` function."))
    
    # This will test the body of the function definition, and see if the function sum() is used.
    # Note that the generated feedback will be preceded by: 'In your definition of `to_decimal()`, ...'
    # So if the last test doesn't pass, this feedback will be generated:
    #     In your definition of `to_decimal()`, you should use the `sum()` function.
    ```

Pitfall: you have to watch out when using `test_function()` in a body test, you should never test arguments
that are only defined within the scope of the function (e.g. function parameters). This is the reason why
we used `args = []` in the last test, because the argument used in `sum()` can not be calculated to verify
in the global scope. This is something which would require architectural changes in the `pythonwhat` package.

## `test_with()`
    
    def test_with(index,
                  context_vals=False,
                  context_tests=None,
                  body=None,
                  undefined_msg=None,
                  context_vals_len_msg=None,
                  context_vals_msg=None,
                  expand_message=True)

In Python, we can use something called context managers. They're formed using the `with` statement. Code using this statement generally looks like this:

    with open('something.txt') as file1, open('something_else.csv') as file2: # the contexts
        # body of the with statement
        # do something with file1 and file2
        # ...

Two important parts can be distinguished: the contexts that are being opened and the body, in which operations are done with these contexts. In this example, two contexts are defined: `open('something.txt')` and `open('something_else.csv')`. The context can be given names (this is optional). In the example, the first one will be called `file1` after the `with` statement, and the second one `file2`. 

`test_with()` is written to allow you to test all these parts of the `with` statement separately.

Say we have a solution like this:
    
    *** =solution
    with open('moby_dick.txt') as moby, open('lotr.txt') as lotr:
        print("First line of Moby Dick: %r." % moby.readline())
        print("First line of The Lord of The Rings: The Two Towers: %r." % lotr.readline())

In this case we want to test a two things: we want them to open up the correct context and we want them to print out the correct things. Say that in this case, we don't care how they name the contexts. The solution uses `moby` and `lotr`, but they can use any name they want. Note these names will not be tested by default, but you can change that by setting `context_vals = True`. So in the SCT, we will use `context_tests` to test the contexts, and `body` to test the body. 

    *** =sct
    def test_with_body():
        test_function('print', 1)
        test_function('print', 2)

    test_with(1,
              context_tests = [
                  lambda: test_function('open'),
                  lambda: test_function('open')
             ],
             body = test_with_body
    )

A little explanation with the arguments `context_tests` and `body`: these arguments both except nested SCTs, which will be tested on the specific parts of the `with` statement. `context_tests` expects a list of lambda functions, or custom defined functions, the index in this list of functions represents the context against which the SCTs in the functions will be tested. The first lambda/custom function in `context_tests` will be tested against the first context. The second against the second context. If only one function is given in `context_tests`, only the first context will be tested. The `body` argument requires one lambda/custom function to be passed, this contains the SCTs that are run against the `with` statement's body.

## `test_or()`

    def test_or(*tests)

This function simply tests whether one of the SCTs passes. You should pass your SCTs within lambda expressions or custom defined functions (like you do for functions like `test_for_loop`, or `test_function_definition`).

TODO: example

## `test_correct()`

    def test_correct(check, diagnose)

This function is a wrapper around `test_or()`. It is very useful to check whether the SCTs in `check` pass, if they don't pass, the SCTs in `diagnose` are ran, they can be used to give some more specific feedback. `test_correct(diagnose, check)` is equivalent with:

    def diagnose_and_check()
        diagnose()
        check()

    test_or(diagnose_and_check, check)

Not that in each case, `test_correct()` HAS to pass `check`. 

Suppose you have the solution:

    *** =solution
    import pandas as pd

    data = pd.read_csv('data.csv')

You want the SCTs to pass when the user somehow manages to obtain the correct value in `data`. If he doesn't, only then we want to give some specific feedback on how he should use `pandas.read_csv()`.

    *** =sct
    test_correct(lambda: test_object('data'), lambda: test_function('pandas.read_csv'))

Note that with this SCT, the user doesn't HAVE to use `pandas.read_csv()`, if he manages to get the correct dataframe into `data` some other way.

## `test_data_frame()`

    def test_data_frame(name,
                        columns=None,
                        undefined_msg=None,
                        not_data_frame_msg=None,
                        undefined_cols_msg=None,
                        incorrect_msg=None)

Test a pandas DataFrame. This methods makes it possible to test the columns of a DataFrame object independently. Only the contents will be tested. Customisable error messages are possible for when there is no object in the scope with name `name`, for when that object is no pandas DataFrame, when there are columns you want to test for which are not defined and when some columns contain bad values. `columns` contains a list of column names, and defaults to `None`. If it's `None`, all columns that are found in the solution environment will be tested.

TODO: example

# About this wiki
This documentation lists the current functionality available in `pythonwhat`, together with examples. Different use cases and subtleties are pointed out. For details concerning all functions, refer to the documentation. After reading through this documentation, writing SCTs yourself for DataCamp hopefully becomes a painless experience. If this is not the case and you think improvements to `pythonwhat` and this documentation are possible, [please let us know](mailto:content-engineering@datacamp.com)!