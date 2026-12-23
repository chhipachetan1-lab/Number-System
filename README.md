# Number System Converter Project

[Preview 🌐] https://chhipachetan1-lab.github.io/Number-System/

A C program that converts numbers between Decimal, Binary, Octal and HexaDecimal, with a web page that displays its source code and sample output.

## Features

- Menu-driven console program with 12 conversions
- One shared `convert()` function used by all conversion functions
- Web page with line-numbered code, a Copy button and sample output

## Conversions

| From | To |
|---|---|
| Decimal | Binary, Octal, HexaDecimal |
| Binary | Decimal, Octal, HexaDecimal |
| Octal | Decimal, Binary, HexaDecimal |
| HexaDecimal | Decimal, Binary, Octal |

## How to use

1. Open `index.html` in a browser.
2. Click **Converter** to see the code and output.
3. Click **Copy** to copy the code.

To run the program, save the copied code as `project.c` and compile it with a compiler that supports `conio.h`, such as Turbo C or MinGW.

## Sample output

```
Enter Your Choice..1

Decimal To Binary

Enter a Number -- 25

Answer of 25 is -- 11001
```

## Limitations

- Works with non-negative whole numbers.
- Input is not validated.
- Each run performs one conversion.

## Author

**Chetan Chhipa**
BCA, 1st Semester, Dezyne École College
