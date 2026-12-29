# SWYNEX-Specify-logic
A simulated digital controller logic specification project focused on Boolean logic design, truth table generation, clock/reset assumptions, and validation of input-output behaviour. Includes structured test cases, validation evidence, and reproducible documentation using synthetic practice data.
# Digital Controller – Logic Specification

## Project Overview

This project focuses on specifying and validating the logic of a simulated digital controller using Boolean algebra and truth table analysis.

The assignment uses synthetic practice data to define input-output relationships, derive the corresponding Boolean expression, establish clock/reset assumptions, and validate the expected behaviour of the controller.

The primary objective is to convert structured input data into a documented and verifiable digital logic specification.

## Objectives

- Analyse the supplied practice dataset.
- Identify the logical relationship between inputs and output.
- Construct a complete truth table.
- Derive and document the Boolean expression.
- Define clock and reset assumptions.
- Perform validation using normal, missing-input, and constraint-violation cases.
- Maintain reproducible input-to-output documentation.

## Input Specifications

The controller uses four binary input signals and one output signal.

| Signal | Description |
|---|---|
| `reset` | Reset control (active HIGH) |
| `enable` | Controller enable input |
| `input_a` | First logical input |
| `input_b` | Second logical input |
| `expected_output` | Expected controller output |

Each input is expected to have a binary value (0 or 1).

## Logic Specification

Based on the supplied 16-record practice dataset, the output is HIGH only when:

- Reset is LOW.
- Enable is HIGH.
- Input A is HIGH.
- Input B is HIGH.

### Boolean Expression

Let:

- R = Reset
- E = Enable
- A = Input A
- B = Input B
- Y = Output

The derived Boolean expression is:

**Y = R' · E · A · B**

The output is LOW for all other input combinations.

### Logic Interpretation

The controller implements a four-condition AND operation, with an active-HIGH reset input that inhibits the output.

## Clock and Reset Assumptions

### Reset
- Reset is active HIGH.
- When reset is asserted, the output is forced LOW.
- Normal logical evaluation occurs when reset is LOW.

### Clock
- The supplied dataset does not contain a clock input.
- The specified logic is combinational.
- No clock edge or sequential state storage is required.
- A future synchronous implementation would require separate clock and state assumptions.

## Dataset

The project uses the following supplied practice files:

- `practice-data.csv` – Original input dataset containing 16 records.
- `data-dictionary.csv` – Definitions and descriptions of the input fields.
- `validation-template.csv` – Template for recording validation results.

The original dataset is preserved without modifying its contents.

## Validation Strategy

The implementation is intended to be evaluated using at least three validation scenarios.

| Test ID | Test Scenario        | Expected Behaviour              |
| T01     | Normal input         | Output LOW                      |
| T02     | Missing input        | Reject incomplete input         |
| T03     | Constraint violation | Reject invalid binary values    |

Additional tests should verify the HIGH-output condition and reset behaviour.

Validation results will record:

- Test identifier
- Expected result
- Observed result
- Pass/fail status
- Supporting evidence

A test must only be marked PASS when observed results agree with the expected behaviour.

## Project Workflow

1. Inspect the original practice dataset and data dictionary.
2. Create a separate working copy.
3. Analyse the input-output relationships.
4. Derive the Boolean expression.
5. Generate the truth table.
6. Establish clock and reset assumptions.
7. Execute validation scenarios.
8. Record observed results and supporting evidence.
9. Document the implementation and limitations.

## Repository Structure

```text
Specify-Logic/
│
├── practice-data.csv
├── data-dictionary.csv
├── validation-template.csv
│
├── truth-table.csv
│
├── validation-evidence/
│   ├── normal-input.png
│   ├── missing-input.png
│   └── constraint-violation.png
│
├── README.md
└── logic-implementation.py
```

*The implementation script and evidence files are supporting project artifacts and should be added as they are created.*

## Tools and Technologies

- Python – Optional logic implementation and data validation.
- CSV – Input data and validation records.
- Git – Version control.
- GitHub – Project repository and documentation.

## Constraints and Limitations

- The dataset represents a fictional practice case.
- Only binary input values are valid.
- Missing values must not be silently interpreted as zero.
- Invalid input values must be identified and rejected.
- The current specification describes combinational logic rather than a sequential controller.
- The derived logic is based on the supplied practice dataset.

## Reproducibility

To reproduce the project:

1. Clone or download this repository.
2. Inspect the original CSV files.
3. Follow the logic specification documented above.
4. Generate the truth table.
5. Execute the documented validation cases.
6. Compare observed results against expected results.
7. Review the validation evidence and report.

## Project Status

**Current Stage:** Logic Specification

**Next Stages:** Implementation → Validation → Documentation → Final Review

*This repository is an educational digital electronics project developed using synthetic practice data. It does not represent a real client engagement or production controller.*
