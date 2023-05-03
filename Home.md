Args parse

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

