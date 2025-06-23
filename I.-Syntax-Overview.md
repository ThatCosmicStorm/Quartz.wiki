# I. Syntax Overview

## I.A. Pipe-Based Composition

- The foundation of Quartz is pipe-based composition using the `>>` operator.
- It elegantly passes data "through the pipe."

``` qrtz
// Through the pipe
"hello" >> trim >> upper >> write

// Down the pipe
"hello"
>> trim
>> upper
>> write
```

- You take a value or a variable initialized with a value, and you can pipe it through multiple commands.
- This is opposed to more conventional methods as shown below (in Python).

``` py
str = "hello"
str = str.strip()
str = str.upper()
print(str)

// Condensed
print("hello".strip().upper())
```

## I.B. Defining Functions

``` qrtz
```

...
More coming soon!
