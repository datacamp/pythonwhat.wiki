    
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
