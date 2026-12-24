# Practical 12 — Even numbers in a given range

## Aim
Develop a RAPTOR flowchart for even numbers in a given range.

Inclusive integer range. If first > last, no numbers are printed.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT first (prompt: "Enter first")
    INPUT last (prompt: "Enter last")
    i <- first
    LOOP (exit when i > last)
        IF i mod 2 = 0 THEN
            OUTPUT i
        END IF
        i <- i + 1
    END LOOP
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `even_numbers_range.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 3, 11

Expected console output:
4
6
8
10
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
