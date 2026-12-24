# Practical 11 — Salary calculation with allowances

## Aim
Develop a RAPTOR flowchart for salary calculation with allowances.

HRA and DA percentages are user inputs; other allowance is a fixed amount. Gross salary before deductions. No rates are prescribed in the question.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT basic (prompt: "Enter basic")
    INPUT hra_rate (prompt: "Enter hra_rate")
    INPUT da_rate (prompt: "Enter da_rate")
    INPUT other_allowance (prompt: "Enter other_allowance")
    hra <- basic * hra_rate / 100
    da <- basic * da_rate / 100
    gross <- basic + hra + da + other_allowance
    OUTPUT hra
    OUTPUT da
    OUTPUT gross
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `salary_allowances.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 20000, 20, 10, 1000

Expected console output:
4000.0
2000.0
27000.0
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
