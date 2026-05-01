# CPP Module 00 (CPP00) - 42 School

This repository contains my solutions for **42 School C++ Module 00**.  
The goal of this module is to learn the very basics of **C++ (C++98)** and **object-oriented programming**.

---

## Requirements (Subject Summary)

- Must compile with **C++98**: `-std=c++98`
- Must use flags: `-Wall -Wextra -Werror`
- Forbidden in general rules:
  - `printf`
  - `malloc/free/*alloc`
  - external libraries
  - (usually) `using namespace ...` / `friend`
- Output format must match the subject examples  
  - For **ex02**, output must match the provided `.log` **except timestamps**

---

## Project Structure

```
ex00/    # Megaphone
ex01/    # PhoneBook
ex02/    # Account (optional in the module, but implemented here)
```

---

# ex00 - Megaphone

## Goal

Read command-line arguments and print them in **uppercase**.  
If no argument is provided, print the required fallback message.

## Build & Run

```bash
cd ex00
make
./megaphone "abc"
```

### Tip (zsh)

In **zsh**, `!` triggers *history expansion*. Use single quotes:

```bash
./megaphone 'abc123!? xyz'
```

## Concepts Learned

- `main(int argc, char** argv)` and command-line arguments
- `<iostream>` and `std::cout`
- `<cctype>` and `std::toupper`
- Safe character conversion with `unsigned char`
- Basic loops and string traversal

---

# ex01 - PhoneBook

## Goal

Implement a small interactive phonebook with:

- `ADD`: store a new contact (fields cannot be empty)
- `SEARCH`: display a table of contacts and show full details by index
- `EXIT`: quit the program

Constraints:

- Maximum **8 contacts**
- The **9th** overwrites the **oldest**
- **No dynamic allocation** (`new` not allowed for storage)

## Build & Run

```bash
cd ex01
make
./phonebook
```

## Features

- Fixed-size storage: `Contact contacts[8]`
- Input reading with `std::getline` (supports spaces)
- Safe handling of:
  - empty input
  - invalid index
  - EOF (Ctrl+D)
- Table formatting:
  - width **10**
  - right-aligned
  - truncation with `.`

## Concepts Learned

- Classes, objects, and encapsulation (`private` / `public`)
- Member functions and attributes
- `std::string` basics: `size()`, `substr()`, `empty()`
- Robust input handling using `std::getline`
- Output formatting with `<iomanip>`: `std::setw`, `std::setfill`
- Simple data-structure logic: circular overwrite buffer

---

# ex02 - Account (Optional)

## Goal

Rebuild `Account.cpp` using:

- `Account.hpp` (given interface)
- `tests.cpp` (given tester)
- a reference `.log` output

Output must match the log **except the timestamp**.

## Build & Run

```bash
cd ex02
make
./account > my_output.txt
```

## Concepts Learned

- `static` members: shared class-level counters
- Constructors / destructors and object lifecycle
- Timestamp formatting using `<ctime>`: `time`, `localtime`, `tm`
- Strict output formatting to match a reference log

---

## Notes

This project targets **C++98** on purpose to focus on fundamentals before moving to modern C++ features in later modules.

---

## Contributor

yuezhang914


