    test_or(*tests)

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
