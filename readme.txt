# Simple Calculator Using Verilog

## Project Description

This project implements a **Simple Calculator** using Verilog HDL.

The calculator performs basic arithmetic operations on two 4-bit unsigned binary numbers.

The supported operations are:

* Addition
* Subtraction
* Multiplication
* Division

The operation is selected using a 2-bit operation selector.

## Inputs and Outputs

| Signal   | Direction | Width | Description                |
| -------- | --------- | ----: | -------------------------- |
| `A`      | Input     | 4-bit | First number               |
| `B`      | Input     | 4-bit | Second number              |
| `Op`     | Input     | 2-bit | Operation selector         |
| `Result` | Output    | 8-bit | Calculation result         |
| `Error`  | Output    | 1-bit | Division-by-zero indicator |

## Operation Table

| `Op` | Operation | Description |
| ---- | --------- | ----------- |
| `00` | ADD       | A + B       |
| `01` | SUB       | A - B       |
| `10` | MUL       | A × B       |
| `11` | DIV       | A ÷ B       |

## Working Principle

The calculator receives two 4-bit unsigned numbers, `A` and `B`.

The `Op` input selects the required arithmetic operation.

### Addition

```text id="9o7nkl"
Op = 00

Result = A + B
```

### Subtraction

```text id="ec2q6w"
Op = 01

Result = A - B
```

### Multiplication

```text id="k1qg0d"
Op = 10

Result = A × B
```

### Division

```text id="j50l3d"
Op = 11

Result = A ÷ B
```

If `B = 0` during division, the `Error` output becomes `1`.

## Block Diagram

```text id="6b2v7d"
       A[3:0] ───────┐
                     │
       B[3:0] ───────┼──> +----------------+
                     │    |                |
       Op[1:0] ──────┼───>|   Calculator   |──> Result[7:0]
                     │    |                |
                     │    +----------------+
                     │             |
                     │             v
                     └──────────> Error
```

## Example Calculations

### Addition

```text id="3m6xnj"
A = 5
B = 3
Op = 00

Result = 5 + 3 = 8
```

### Subtraction

```text id="0vsgx7"
A = 9
B = 4
Op = 01

Result = 9 - 4 = 5
```

### Multiplication

```text id="ex4qib"
A = 6
B = 3
Op = 10

Result = 6 × 3 = 18
```

### Division

```text id="f7h6s1"
A = 12
B = 3
Op = 11

Result = 12 ÷ 3 = 4
```

## Files

* `README.md` - Project documentation
* `calculator.v` - Verilog calculator design
* `calculator_tb.v` - Testbench
* `output.txt` - Simulation output

## Tools Required

* Icarus Verilog
* VS Code or another text editor
* GTKWave (optional)

## How to Run

### Compile

```bash id="fujg6p"
iverilog -o calculator_sim calculator.v calculator_tb.v
```

### Run Simulation

```bash id="d0o3qg"
vvp calculator_sim
```

### Save Output

```bash id="8q1y8p"
vvp calculator_sim > output.txt
```

## Result

The Verilog-based simple calculator successfully performs addition, subtraction, multiplication, and division on two 4-bit unsigned numbers. The testbench verifies all four operations and also checks the division-by-zero condition.
