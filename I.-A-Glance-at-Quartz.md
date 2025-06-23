# I.A. Pipelines

- The **heart of Quartz** is the pipe operator `>>`.
- It lets you pass values from one transformation to the next.
- As a sequence of steps, the code becomes more readable.

``` qrtz
// Through the pipe
"hello" >> trim >> upper >> write

// Down the pipe
"hello"
>> trim
>> upper
>> write
```

- You take a value or a variable, and you can pipe it through multiple commands.
- This is opposed to more conventional methods as shown below in Python.

``` py
str = "hello"
str = str.strip()
str = str.upper()
print(str)

// Condensed
print("hello".strip().upper())
```

- Even using functions looks a bit clunky!

``` py
str = "hello"
str = strip(str)
str = upper(str)
print(str)

// Condensed
print(upper(strip(str)))
```

- In Quartz, there are no "methods," **only functions**.

# I.B. Control Flow

- Conditional logic *naturally fits* into pipelines using `if`, `otif`, and `else`.

``` qrtz
score // Given this variable is already defined.
>> if   >= 90 ~> "A"
>> otif >= 80 ~> "B"
>> else       ~> "C"
```

# I.C. Functions & Definitions

- Functions are defined using `define`.
- They take arguments and return the *final value of their body expression*.

``` qrtz
define greet(name) {
    "Hello, "
    >> ++ name
}
```

# I.D. Variables & Assignment

- Variables are initialized using `=`.
- The mutability needs to be initialized too.
- Changing a variable's value can also simply be done with `<-`.

``` qrtz
num5         = 5           // Immutable by default.
mut username = "Randi"

username <- "Jane"
```

# I.E. Implying & Helping

- You can pass functions with *multiple arguments* like `append` **much easier**.

``` qrtz
mut items = []
items
>> append(".")
```

- A great debugging tool is `tap`.
- It can show what a value looks like at a certain point in the pipe.
- `tap` differentiates this value with a `tap` prefix when run.
- This can help to find where "the" problem occurred in large projects.

``` qrtz
items
>> append(".") >> tap
>> append("=") >> tap
>> append(",")
>> write

// When run
tap ["."]
tap [".", "="]

[".", "=", ","]
```