# Practical 09 — Simple interest

## Aim
Develop a RAPTOR flowchart for simple interest.

Rate is annual percentage and time is in years.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT principal (prompt: "Enter principal")
    INPUT rate (prompt: "Enter rate")
    INPUT time (prompt: "Enter time")
    interest <- principal * rate * time / 100
    OUTPUT interest
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `simple_interest.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 10000, 5, 2

Expected console output:
1000.0
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
