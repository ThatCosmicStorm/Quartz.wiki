## I.A. Pipelines

- The **heart of Quartz** is the pipe operator `>>`.
- It lets you pass values from one transformation to the next.
- As a *simple sequence of steps*, the code becomes more readable.

``` qrtz
// Through the pipe
"hello" >> trim >> upper >> print

// Down the pipe
"hello"
>> trim
>> upper
>> print
```

- You take a value or a variable, and you can pipe it through multiple commands.
- This is opposed to more conventional methods as shown below in Python.

``` py
str = "hello"
str = str.strip()
str = str.upper()
print(str)

# Condensed
print("hello".strip().upper())
```

- Even using functions looks a bit clunky!

``` py
str = "hello"
str = strip(str)
str = upper(str)
print(str)

# Condensed
print(upper(strip(str)))
```

- In Quartz, there are no "methods," **only functions**.

## I.B. Comments

- To write a comment, use `//`.

```qrtz
// This is a comment
code stuff // This is also a comment

// This is
// a multiline
// comment.
```

## I.C. Variables & Constants

### I.C.1. Initialization

- Variables and constants are initialized using `=`.

``` qrtz
username = "Randi"     // Variable by default
const num = 5          // `const` prefix makes it a constant
```

### I.C.2. Reassignment

- Reassigning a variable's value is done with `<-`.
- A constant cannot be reassigned.

``` qrtz
username <- "Jane"     // Variable reassigned the value `"Jane"`
num <- 10              // ERROR: Cannot reassign a constant.
```

## I.D. Data Types

- `int` for integers
  - `0`, `1`
- `float` for floating-point numbers
  - `1.5`, `.3`, `2.`
- `str` for strings
  - `"string"`, `'string'`

---

- `tuple` for tuples (same data type)
  - `(1, 2)`
- `list` for lists (multiple data types)
  - `["string", 1]`
- `hash` for hash maps
  - `#["name" , "Li" ; "ability", "none"]`

---

- `bool` for Boolean values
  - `True`, `False`

---

- `None` for no value

## I.E. Functions

- Functions are defined using `define`.
- They take arguments and, by default, return the *final value of their body expression*.

``` qrtz
define Greet(name: str) str {
    "Hello, " ++ name     // `++` is for concatenation
}
```

## I.F. Implictness & Debug Help

### I.F.1. Implying the First Argument

- Functions like `append` are **clearer** and *easier to use*.

``` qrtz
items = []

items
>> append "."         // ["."]


user_input = "amongst us"

user_input
>> appendTo items     // [".", "amongst us"]
```

### I.F.2. Debugging Help

- A great debugging tool is `tap`.
- It can show what a value looks like at a certain point in the pipe.
  - `tap` differentiates this value with a `tap` prefix when run.
- This can help to find "the" data modification problem in large projects.

``` qrtz
items = []

items
>> append "." >> tap
>> append "=" >> tap
>> append ","
>> print

// When run, displays
tap ["."]
tap [".", "="]

[".", "=", ","]
```

## I.G. Control Flow

- Conditional logic works in and out of pipelines.

### I.G.1. Outside

``` qrtz
num = 5

if num < 5 {
    write "Less than 5!"
} else if num == 5 {
    write "Is 5!"
} else {
    write "More than 5!"
}
```

### I.G.2. Inside

``` qrtz
num = 5

num
>> match {
    < 5 ~> write "Less than 5!"
    5   ~> write "Is 5!"
    _   ~> write "More than 5!"
}
```

## I.H. Before Moving On

- There are a lot of concepts briefly covered here, but there is a lot more depth to be had.
- This page is ***definitely*** going to be revisited and changed *a lot*.
  - Quartz won't be solid (or crystal) for *a while*.