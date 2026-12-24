# Practical 10 — Even or odd

## Aim
Develop a RAPTOR flowchart for even or odd.

Input an integer.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT n (prompt: "Enter n")
    IF n mod 2 = 0 THEN
        OUTPUT "Even"
    ELSE
        OUTPUT "Odd"
    END IF
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `even_odd.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 17

Expected console output:
Odd
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
