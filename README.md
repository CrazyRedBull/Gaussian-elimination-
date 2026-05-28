# Gaussian Elimination Solver

A Java implementation of the Gauss-Jordan elimination algorithm for solving systems of linear equations.

## Overview

This project solves systems of linear equations using Gaussian elimination with row reduction to Reduced Row Echelon Form (RREF).

## Features

- Input validation for equations and variables
- Automatic matrix row operations (swap, scale, add)
- RREF computation
- Solution type detection (unique, infinite, or no solution)
- Interactive output options

## Project Structure

```
src/
├── GuassJordan.java     # Main entry point
├── Guassian.java        # RREF algorithm implementation
├── Matrix.java          # Base matrix operations
└── InputHandler.java    # User input handling
```

## Compilation

```bash
javac src/*.java
```

## Usage

```bash
java -cp src GuassJordan
```

Follow the prompts to:
1. Enter the number of equations
2. Enter the number of variables
3. Input coefficients and constants
4. View the RREF matrix (optional)

## Example

For the system:
- 2x + y = 5
- x - y = 1

```
Number of equations: 2
Number of variables: 2
Equation 1, Variable 1: 2
Equation 1, Variable 2: 1
Equation 1, Constant: 5
Equation 2, Variable 1: 1
Equation 2, Variable 2: -1
Equation 2, Constant: 1
```

Output:
```
x1 = 2.0
x2 = 1.0
```

## License

MIT License - See LICENSE file for details
