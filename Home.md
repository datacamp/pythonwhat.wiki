# What's pythonwhat?

`pythonwhat` is a Python package that can help you write submission correctness tests (or SCTs) for interactive DataCamp exercises. It allows you to easily compare parts in the solution code with parts that the student submits. Most functions in `pythonwhat` will allow you to define feedback for specific errors which the student has made, or will automatically generate a feedback message. A complete SCT for an interactive Python exercise should consist of a group of `pythonwhat` functions that will, ideally, lead the student toward a correct submission with tailored feedback messages.

At the moment, pythonwhat is heavily based on its *sister* package, `testwhat`, which was created to write SCTs for interactive R exercises. 

# How does it work

When a student starts an exercise on DataCamp, a Python session is started and the `pre_exercise_code` (PEC) is run. This is code that initialises the local environment such that students can start coding the essence of the topics treated instead of worrying about loading in data and packages.

When a student submits an answer, his or her code is executed and the output is shown in the student's browser. Also the solution of the exercise (that the course author has coded) is run in another environment. There are a few important resources to correct a student's code:

- The student's code as text <-> the solution's code as text
  Something about `test_function()`/`test_student_typed()` here
- The student's end environment <-> the solution's end environment
  Something about `test_object()` here
- The output of the evaluation of the student's code
  SOmething about `test_output_contains()` here

These resources are hold in a `State` object inside `pythonwhat` and are initialised each time `test_exercise()` is called. In your Python SCTs, you can use a variety of `pythonwhat` helper functions to test these resources. If one of these helper test functions fail, the corresponding feedback will be sent to the student. If no test function fails, a success message is sent to the student. This message can be set by using the `success_msg()` helper function.

# How to use it?

Tons of SCT examples are available in the [source files of the introduction to Python course](http://www.github.com/datacamp/courses-intro-to-python). In the `chapterX.md` files there, you can see the SCTs that have been written for several exercises.

This wiki features some additional use cases, with an explanation for several helper test functions that can be used and why to use them.

- [**Example 1: NormalExercise**](https://github.com/datacamp/pythonwhat/wiki/Example-1:-NormalExercise)
- [**Example 2: NormalExercise**](https://github.com/datacamp/pythonwhat/wiki/Example-2:-NormalExercise)
- [**Example 3: NormalExercise**](https://github.com/datacamp/pythonwhat/wiki/Example-3:-NormalExercise)
- [**Example 4: MultipleChoiceExerise**](https://github.com/datacamp/pythonwhat/wiki/Example-4:-MultipleChoiceExercise)

# About this wiki
This documentation lists the current functionality available in `pythonwhat`, together with examples. Different use cases and subtleties are pointed out. For details concerning all functions, refer to the documentation. After reading through this documentation, writing SCTs yourself for DataCamp hopefully becomes a painless experience. If this is not the case and you think improvements to `pythonwhat` and this documentation are possible, [please let us know](mailto:content-engineering@datacamp.com)!