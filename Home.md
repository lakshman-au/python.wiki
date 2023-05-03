**### **# Command Line Arguments****

Step 1: Import the argparse module
```
import argparse
```

Step 2: Create a parser object
```
parser = argparse.ArgumentParser(description='Description of your program')
```

Step 3: Add arguments to the parser object using `add_argument()`
```
parser.add_argument('argument', help='Description of the argument')
```
The first argument to `add_argument()` is the name of the argument. You can specify the type of the argument using the `type` parameter, and you can set a default value using the `default` parameter.

Step 4: Parse the command-line arguments using `parse_args()`
```
args = parser.parse_args()
```

Step 5: Access the arguments using dot notation
```
print(args.argument)
```

Here is an example of a complete Python script that uses `argparse` to parse command-line arguments:
```
import argparse

parser = argparse.ArgumentParser(description='This is a description of the program')

parser.add_argument('name', type=str, help='Your name')
parser.add_argument('--age', type=int, default=18, help='Your age')

args = parser.parse_args()

print(f"Hello, {args.name}! You are {args.age} years old.")
```
This script expects the user to provide a name as a positional argument, and it also accepts an optional `--age` argument. If the user does not provide an age, it defaults to 18.

To run the script, you would use the following command:
```
python my_script.py John --age 25
```
This would output:
```
Hello, John! You are 25 years old.
```

# **Args & Kwargs**

Sure, here are some examples of using `*args` and `**kwargs` in Python:

Example 1: Using *args to accept an arbitrary number of positional arguments

```python
def multiply(*args):
    result = 1
    for arg in args:
        result *= arg
    return result

print(multiply(2, 3, 4)) # Output: 24
print(multiply(5, 10, 20, 30)) # Output: 30000
```

In this example, the `multiply()` function accepts an arbitrary number of positional arguments using the `*args` syntax. The function multiplies all the arguments together and returns the result.

Example 2: Using **kwargs to accept an arbitrary number of keyword arguments

```python
def print_person_details(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_person_details(name='John', age=25, city='New York')
```

In this example, the `print_person_details()` function accepts an arbitrary number of keyword arguments using the `**kwargs` syntax. The function prints out each key-value pair in the `kwargs` dictionary.

Example 3: Using both *args and **kwargs in a function

```python
def my_function(*args, **kwargs):
    print(f"args: {args}")
    print(f"kwargs: {kwargs}")

my_function(1, 2, 3, name='John', age=25)
```

In this example, the `my_function()` function accepts both arbitrary positional and keyword arguments. The `*args` syntax captures all the positional arguments and the `**kwargs` syntax captures all the keyword arguments. The function then prints out both sets of arguments.

### **Sub_parsers**



In `argparse`, a subparser is created using the `add_subparsers()` method, which returns a subparser object. Each subcommand is then added to the subparser object using the `add_parser()` method. 

Here's an example of how you can create a subparser object with two subcommands:

```python
import argparse

parser = argparse.ArgumentParser()
subparsers = parser.add_subparsers()

foo_parser = subparsers.add_parser('foo', help='foo subcommand help')
foo_parser.add_argument('arg1', help='foo subcommand positional argument')
foo_parser.add_argument('--foo-arg', help='foo subcommand optional argument')

bar_parser = subparsers.add_parser('bar', help='bar subcommand help')
bar_parser.add_argument('arg1', help='bar subcommand positional argument')
bar_parser.add_argument('--bar-arg', help='bar subcommand optional argument')

args = parser.parse_args()
```

In this example, we create a main parser object `parser` and a subparser object `subparsers`. We then add two subcommands (`foo` and `bar`) to the subparser object using `add_parser()`. For each subcommand, we define any positional or optional arguments using the appropriate `add_argument()` method.

Once the subparsers have been defined, we parse the arguments using `parser.parse_args()` and store the result in the `args` variable.

To use `*args` and `**kwargs` with the subcommands, we can define functions that accept them as arguments. For example:

```python
def foo_function(*args, **kwargs):
    print(f"foo_function called with args={args} and kwargs={kwargs}")

def bar_function(*args, **kwargs):
    print(f"bar_function called with args={args} and kwargs={kwargs}")
```

These functions can then be called depending on which subcommand was used. We can do this by checking the `args` variable to see which subcommand was selected and passing the appropriate arguments to the function. For example:

```python
if args.subcommand == 'foo':
    foo_function(args.arg1, **vars(args)['foo_arg'])
elif args.subcommand == 'bar':
    bar_function(args.arg1, **vars(args)['bar_arg'])
```

In this example, we use the `args.subcommand` attribute to determine which subcommand was selected. We then pass the positional argument (`args.arg1`) and any optional arguments (`vars(args)['foo_arg']` or `vars(args)['bar_arg']`) to the appropriate function using `*args` and `**kwargs`.




