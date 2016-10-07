The Basics
----------
[TODO: what should be added here?]

Subtests and Context Vals
---------------------------

Many tests work by zooming in on a specific piece of code, and breaking it in to parts.
For example, [test_list_comp](test_comprehension) examines list comprehensions by breaking them into 3 parts: `body`, `comp_iter`, and `ifs`. This is shown below.

```[i**2 for i in range(10) if i>2]``` -> ```[BODY for i in COMP_ITER if IFS]```

(TODO: make proper diagram?)

Each of these 3 parts may be tested individually using any other test function.
For example, in order to test the comprehension above, we could create the following exercise.

*** =solution
```{python}
L2 = [i**2 for i in range(0,10) if i>2]
```

*** =sct
```{python}
def test_multiple_contexts():
    for ii in range(5):
        test_expression_result(context_vals = [ii])

test_list_comp(index = 1, 
    body=lambda: test_expression_result(context_vals = [2]),
    comp_iter = lambda: test_expression_result(),
    ifs = [test_multiple_contexts],
)
```

Note that the subtest for each part is passed as an argument to `test_list_comp`.
The argument name is simply the name of the part being tested.
Each subtest is inside of a lambda or new function (e.g. `test_multiple_contexts`, [see Sub-SCTs](Sub-SCTs)), to indicate that `test_list_comp` will run it once it grabs the right part to test. 
We'll cover each sub-test individually--but for convenience, below is a table listing each part of the list comprehension in the solution.

* BODY: `i**2`
* COMP_ITER: `range(0,10)`
* IFS: [`i>2`]

(The IFS part is in a list, because a list comprehension may have multiple if statements. We'll explain below.)

### Finding the Right List Comprehension in Student Code

Remember that `test_list_comp` first has to find the corresponding list comprehension in a students submission.
If it can't find a submission, it will fail before (as you may have guessed) run any sub-tests!

### body

The part from the solution we want to test is `i**2`, and the sub-test for this part is

```{python}
lambda: test_expression_result(context_vals = [2])
```

When running the subtest, the BODY part of both the solution and submission code will be treated as if they were the only code submitted.
For example, if a student submitted `[j**2 for COMP_ITER if IFs]`, then the tests will run as if `j**2` and `i**2` were all the code for the submission and solution, respectively.

However, two important problems arise for grading this SCT:

1. An instructor might not care about whether the student used the variable `j` or `i`
2. If the only code submitted is `j**2`, then we need to assign a value to `j` before testing.

In order to solve these problems, the `context_vals` argument specifies a value that `i` and `j` should be set to in their respective submissions, prior to testing the result of each expression. For example in this case, `i` and `j` are set to 2 before comparing their expressions to eachother (e.g. `i**2` => `2**2` == `2**2` <= `j**2`).

You may have noticed that `j*2` => `2*2` will also pass this test, so an instructor might want to test with multiple cases of context_vals. This is what the function `test_multiple_contexts` above does, and is explained when discussing the IFS part. (TODO: link)


### comp_iter

The COMP_ITER part from the solution we want to test is `range(0,10)`, and the sub-test for this part is

```{python}
lambda: test_expression_result()
```

As with all other parts, The COMP_ITER part of both the solution and submission code will be treated as if they were the only code submitted.
For example, if a student submitted `[BODY for i in range(11) if IFs]`, then the tests will run as if `range(11)` and `range(0,10)` were all the code for the submission and solution, respectively.
In this sense, subtests can be designed as if that's all you are testing, so `test_expression_result()` will just compare the output of these two expressions to eachother.

(TODO: test in teach editor when `test_expression_result` is replaced with `test_function`, find edge cases)

One important case to note is that when you have a list comprehension embedded inside of another, it may require setting a context value. For example, in `[[j in range(i)] for i in range(10)]`, the `range(i)` is a COMP_ITER part, but needs `i` to be set before testing. This is explained in the Nested List Comprehension section (TODO: add link).

### ifs

When a list comprehension uses a single if statement, the IFS part works identically to the BODY and COMP_ITER parts, in that it tests a part as if it were the only code submitted. 

For the example above, the part of interest is `i > 2`, and it's subtest is

```{python}
def test_multiple_contexts():
    for ii in range(5):
        test_expression_result(context_vals = [ii])
```

In this case, if a student submitted a list comprehension like `[BODY for j in COMP_ITER if j > 3]`, then the subtest would be comparing the code `j > 3` and `i > 2` for the submission and solution, respectively. 
As setting each variable to a value like 4 will produce the same result (`i > 4` => `4 > 2` == `4 > 3` <= `j > 3`), an instructor may want to test multiple cases for context values.
The subtest `test_multiple_contexts` does this by using a loop to run 5 cases of `test_expression_result`, with context values ranging from 0 to 4 (i.e. `range(5)`).

However, there is one important exception for an IFS part: it might contain multiple filter statements. A filter statement is simply any if statement following the iterator. 
For example, `[k for k in range(20) if (k > 5) if (k != 7)]` has two filter statements, `if (k > 5)` and `if (k != 7)`. 
Because of this, the `ifs` argument of `test_list_comp` takes a list of subtests, each corresponding to the if statement it wants to test (e.g. first, second, third..).


Understanding Parts
-------------------

### Overview of test functions that use parts

(TODO: test_function, test_list_comp, test_dict_comp, etc.., diagram for part break-up in each)

### Parts made of complex expressions

(TODO: inline if expression in list comprehension)

*** =solution
```{python}
L3 = [i**2 if i> 5 else 0 for i in range(0,10)]
```

*** =sct
```{python}
test_list_comp(comp_iter = lambda: test_expression_result(),
                         body = lambda: test_if_exp(
                                   body=lambda: test_student_typed(r"\s*i\*\*2\s*"),
                                   test= lambda: test_expression_result(context_vals = [6]),
                                   orelse= lambda: test_expression_result()))
))
```


Embedded List Comprehensions (Parts of Parts)
-------------------------------------------------

(TODO: nested list comprehensions, it's parts all the way down!)


*** =solution
```{python}
matrix = [[col for col in range(3)] for row in range(5)]
```

*** =sct
```{python}
def inner_list_comp():
    test_list_comp(body = lambda: test_expression_result(context_vals=[2]),
                   comp_iter = lambda: test_expression_result())
test_list_comp(body = inner_list_comp, 
               comp_iter = lambda: test_function('range'))
```

Understanding Context Vals
--------------------------

(TODO: examples with multiple iterator variables)

