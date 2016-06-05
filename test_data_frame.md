
    def test_data_frame(name,
                        columns=None,
                        undefined_msg=None,
                        not_data_frame_msg=None,
                        undefined_cols_msg=None,
                        incorrect_msg=None)

Test a pandas DataFrame. This methods makes it possible to test the columns of a DataFrame object independently. Only the contents will be tested. Customisable error messages are possible for when there is no object in the scope with name `name`, for when that object is no pandas DataFrame, when there are columns you want to test for which are not defined and when some columns contain bad values. `columns` contains a list of column names, and defaults to `None`. If it's `None`, all columns that are found in the solution environment will be tested.

TODO: add example
