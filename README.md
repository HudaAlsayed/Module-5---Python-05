# Discovery Piscine – Module 5: Python

## Overview

Module 5 focuses on Python Lists and their associated functions. It introduces list creation, list manipulation, loops, conditional statements, sets, and command-line arguments.

## Folder Structure

```text
module5/
├── ex00/
│   └── create_list.py
├── ex01/
│   └── play_with_lists.py
├── ex02/
│   └── play_with_lists.py
├── ex03/
│   └── play_with_lists.py
└── ex04/
    └── parameters.py
```

## Exercises

### Exercise 00 – create_list

**File:** `create_list.py`

- Create a list of numbers.
- Display the list using `print()`.

**Concepts:** 
- Python lists
- Variables
- `print()`

### Exercise 01 – play_with_lists

**File:** `play_with_lists.py`

- Create an original list.
- Create an empty second list.
- Iterate through the original list.
- Add 2 to every element.
- Store the results in the new list.
- Display both lists.

**Concepts:**
- `for` loops
- `append()`
- List manipulation

### Exercise 02 – play_with_lists++

**File:** `play_with_lists.py`

- Iterate through the original list.
- Process only numbers greater than 5.
- Add 2 to each qualifying number.
- Store the results in a new list.
- Display both lists.

**Concepts:**
- `if` statements
- Comparison operators (`>`)
- `for` loops
- `append()`

### Exercise 03 – play_with_lists+=2

**File:** `play_with_lists.py`

- Build on Exercise 02.
- Remove duplicate values from the output.
- Use Python's `set()` function (mandatory).

**Concepts:**
- Sets
- `set()`
- Unique values
- Lists versus sets

### Exercise 04 – parameters

**File:** `parameters.py`

- Count the number of command-line arguments passed to the program.
- Display the number of parameters.
- Exclude the script name from the count.

**Concepts:**
- `sys` module
- `sys.argv`
- `len()`
- Command-line arguments

## Running the Programs

Navigate to the relevant exercise directory:

```bash
cd ~/discovery_piscine/module5/ex00
```

Make the Python file executable:

```bash
chmod +x create_list.py
```

Run it:

```bash
./create_list.py
```

Repeat for each exercise using its corresponding filename.

## Important Requirements

- Every Python file must be executable.
- Follow the required folder structure.
- Use the requested filenames.
- Exercise 03 must use `set()`.
- Test every program before submission.
- Be prepared to explain your code during peer evaluation.

## What I Learned

Through this module, I practiced:

- Creating and manipulating Python lists.
- Iterating through lists using `for` loops.
- Using conditional statements to filter elements.
- Adding elements using `append()`.
- Removing duplicates using sets.
- Counting command-line arguments using `sys.argv` and `len()`.

---

**42 Amman – Discovery Piscine**  
**Module 5 – Python**
