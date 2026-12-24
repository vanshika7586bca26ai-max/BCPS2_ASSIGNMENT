# Practical 10 — Largest among three numbers

## Aim
Develop a RAPTOR flowchart for largest among three numbers.



## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT a (prompt: "Enter a")
    INPUT b (prompt: "Enter b")
    INPUT c (prompt: "Enter c")
    largest <- a
    IF b > largest THEN
        largest <- b
    END IF
    IF c > largest THEN
        largest <- c
    END IF
    OUTPUT largest
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `largest_of_three.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 12, 45, 30

Expected console output:
45
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
