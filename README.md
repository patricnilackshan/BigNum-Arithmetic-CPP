<div align="center">

# BigNum Arithmetic Library

An arbitrary-precision integer library in C++ with the modular arithmetic operations (addition, multiplication, exponentiation, inverse) needed by public-key cryptosystems.

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

Public-key cryptosystems such as RSA work with integers of 512, 1024, 2048 bits and beyond, far larger than native machine types. This library implements a `BigNum` class that stores numbers as decimal digit vectors and provides full arithmetic, comparison and modular operations on them, plus a built-in demonstration suite and an interactive calculator. It was implemented as an academic assignment for Information Security & Cryptography coursework.

## Features

### Core Arithmetic Operations

- **Addition** (`+`): Arbitrary precision addition with carry handling
- **Subtraction** (`-`): Subtraction with proper borrow propagation
- **Multiplication** (`*`): Standard (schoolbook) multiplication algorithm
- **Division** (`/`): Integer division using long division
- **Modulo** (`%`): Remainder operation with positive result guarantee

### Modular Arithmetic Operations

- **Modular Addition** (`addMod`): `(a + b) mod m`
- **Modular Multiplication** (`mulMod`): `(a * b) mod m`
- **Modular Exponentiation** (`powMod`): `a^b mod m` using fast (square-and-multiply) exponentiation
- **Modular Inverse** (`modInverse`): Find `x` such that `(a * x) ≡ 1 (mod m)` via the Extended Euclidean Algorithm

### Additional Features

- **Comparison Operations**: `==`, `!=`, `<`, `<=`, `>`, `>=`
- **String Representation**: Convert to/from string, plus `>>` / `<<` stream operators
- **Bit Length Calculation**: `getBitLength()` returns the number of bits required
- **Interactive Calculator Mode**: Command-line interface for testing
- **Error Handling**: Division by zero and non-invertible modular inverse raise exceptions

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | C++ (C++11 or later) |
| Containers | STL `std::vector<int>` for digit storage |
| Build | Single translation unit, any g++ / clang++ / MSVC |

## Getting Started

### Prerequisites
- C++ compiler with C++11 support (g++, clang++, or MSVC)

### Installation & Run
```bash
git clone https://github.com/patricnilackshan/bignum-arithmetic-cpp.git
cd bignum-arithmetic-cpp
g++ -o BigNumCalculator src/BigNumCalculator.cpp
./BigNumCalculator
```

On Windows:
```cmd
g++ -o BigNumCalculator.exe src\BigNumCalculator.cpp
BigNumCalculator.exe
```

The program first runs the demonstration suite, then enters interactive mode. Type `quit` to exit.

## Usage

### Library API

`src/BigNumCalculator.cpp` contains both the `BigNum` class and a `main()` function. To reuse the class in another program, copy the class definition (or move it into a header) rather than including the `.cpp` file directly.

```cpp
// Create BigNum objects
BigNum a("12345678901234567890");
BigNum b("98765432109876543210");

// Basic arithmetic
BigNum sum = a + b;
BigNum diff = a - b;
BigNum product = a * b;
BigNum quotient = a / b;
BigNum remainder = a % b;

// Modular operations
BigNum modulus("1000000007");
BigNum mod_sum = a.addMod(b, modulus);
BigNum mod_product = a.mulMod(b, modulus);
BigNum power = a.powMod(BigNum("12345"), modulus);
BigNum inverse = a.modInverse(modulus);
```

### Interactive Mode

```
Available operations: +, -, *, /, %, addmod, mulmod, inverse, pow

Enter operation: mulmod
Enter first number: 123456789
Enter second number: 987654321
Enter modulus: 1000000007
Result: 259106859
```

### Screenshots

| Modular addition | Modular multiplication | Modular inverse |
|:---:|:---:|:---:|
| ![addmod](docs/images/addmod-screenshot.png) | ![mulmod](docs/images/mulmod-screenshot.png) | ![inverse](docs/images/inverse.png) |

### Design Architecture

```cpp
class BigNum {
private:
    vector<int> digits;      // Digits stored in reverse order (least significant first)
    bool is_negative;        // Sign flag

    void removeLeadingZeros(); // Utility function

public:
    // Constructors, operators, and methods...
};
```

**Key design decisions**

1. **Digit representation**: `vector<int>` storing one decimal digit (0-9) per element, least significant digit first. Example: `12345` is stored as `[5, 4, 3, 2, 1]`.
2. **Sign handling**: a separate boolean flag; zero is always positive. This simplifies the arithmetic logic.
3. **Memory management**: automatic leading-zero removal after operations, dynamic resizing via `std::vector`, and copy constructor / assignment operator for safe copying.

### Algorithms

**Addition**
```
1. Handle sign combinations (same sign vs different sign)
2. For same signs: add digit by digit with carry propagation
3. For different signs: convert to subtraction problem
4. Remove leading zeros from result
```

**Multiplication**
```
1. Initialize result array with size = sum of operand sizes
2. For each digit i in first number:
   - For each digit j in second number:
     - Multiply digits and add to result[i+j]
     - Handle carry to result[i+j+1]
3. Remove leading zeros
```

**Modular exponentiation (fast exponentiation)**
```
result = 1
base = base % modulus
while (exponent > 0):
    if (exponent is odd):
        result = (result * base) % modulus
    exponent = exponent / 2
    base = (base * base) % modulus
return result
```

**Extended Euclidean Algorithm (for modular inverse)**
```
function extgcd(a, b):
    if b == 0:
        return (a, 1, 0)
    else:
        (g, y, x) = extgcd(b, a % b)
        return (g, x, y - (a // b) * x)
```

## Project Structure

```
bignum-arithmetic-cpp/
├── src/
│   └── BigNumCalculator.cpp       # BigNum class, demonstration suite and interactive calculator
├── docs/
│   └── images/
│       ├── addmod-screenshot.png  # Modular addition demonstration
│       ├── mulmod-screenshot.png  # Modular multiplication demonstration
│       └── inverse.png            # Modular inverse calculation example
├── README.md
└── LICENSE
```

## Results / Findings

### Demonstration Suite

`demonstrateBigNum()` runs on startup and prints the following checks:

| Test | What it exercises | Example output |
|------|-------------------|----------------|
| 1. Basic operations | Addition, subtraction, multiplication with carries and borrows | `12345678901234567890 + 98765432109876543210 = 111111111011111111100` |
| 2. Modular operations | `addMod` / `mulMod` with the prime modulus `1000000007` | `(a + b) mod m = 333339469` |
| 3. Modular inverse | Extended Euclidean Algorithm, verified by `(a * a^-1) mod m = 1` | `123^-1 mod 1009 = 484` |
| 4. Large numbers | 512-bit number handling and bit-length calculation | `Bit length: 512 bits` |
| 5. Modular exponentiation | Square-and-multiply `powMod` | `12345^67890 mod 1000000009 = 921523788` |

Interactive mode can be used to probe edge cases manually: division by zero, modular inverse of non-coprime numbers, very large operands and negative numbers.

### Complexity

| Operation | Time |
|-----------|------|
| Addition / Subtraction | O(max(n, m)) where n, m are digit counts |
| Multiplication | O(n * m) |
| Division | Long division, repeated subtraction per digit |
| Modular exponentiation | O(log(exp) * M(n)) where M(n) is multiplication time |
| Extended GCD | O(log(min(a, b)) * M(n)) |

Space: O(n) storage per number, O(n + m) temporary space for intermediate results.

### Future Enhancements

- Karatsuba multiplication for very large numbers
- Montgomery reduction for faster modular arithmetic
- Binary (base 2^32) limb representation instead of decimal digits
- Constant-time operations for production cryptographic use
- Hexadecimal input/output

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
