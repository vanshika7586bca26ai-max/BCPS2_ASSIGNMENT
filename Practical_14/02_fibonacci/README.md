# Practical 14 — Fibonacci series

## Aim
Develop a RAPTOR flowchart for fibonacci series.

First terms are 0 and 1. Zero terms prints nothing.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT n (prompt: "Enter n")
    IF n < 0 THEN
        OUTPUT "Invalid number of terms"
    ELSE
        a <- 0
        b <- 1
        i <- 0
        LOOP (exit when i >= n)
            OUTPUT a
            next_term <- a + b
            a <- b
            b <- next_term
            i <- i + 1
        END LOOP
    END IF
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `fibonacci.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 7

Expected console output:
0
1
1
2
3
5
8
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
