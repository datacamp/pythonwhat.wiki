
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
