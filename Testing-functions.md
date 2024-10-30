To use the basic testing framework, there's a function called test_function_value.

## Explanation
The function is declared as follows:

```py
test_function_value(function_to_compare, expected_value, exit_after_result)
```
### Parameters
* function_to_compare: expected type: function, this is the function that you pass for testing
* expected_value: expected type: any, this is what the function_to_compare param is supposed to output
* exit_after_result: expected type: bool, determines whether the program exits after running the tests, default: false

## Examples:

To demonstrate how the library works we have an example function that returns a value:
```py
def test_function(a):
   if(a==5):
     return 0
   return 1
```
Pretty simple, if a is equal to five, it return true, or zero, otherwise it will return 1.

So then, if we run this function through our test function

```py
test_function_value(test_function(5), 0, False) # The test passes, and the application doesn't exit after completing
```
and if the test doesn't pass, it will return like so:
```py
test_function_value(test_function(3), 0, True) # The test fails, and the application exits after running the test
```
## What is this best used for?
This testing function is mostly used for immedient, quick tests to test small scale features. **It may not work properly/is not sustainable if used with large scale features.** For large scale features, see File output of tests(TODO: Add link)