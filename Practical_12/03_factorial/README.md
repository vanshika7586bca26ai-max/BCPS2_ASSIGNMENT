# Practical 12 — Factorial of a number

## Aim
Develop a RAPTOR flowchart for factorial of a number.

Input an integer. 0! = 1.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT n (prompt: "Enter n")
    IF n < 0 THEN
        OUTPUT "Factorial is undefined for negative numbers"
    ELSE
        fact <- 1
        i <- 1
        LOOP (exit when i > n)
            fact <- fact * i
            i <- i + 1
        END LOOP
        OUTPUT fact
    END IF
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `factorial.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 5

Expected console output:
120
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
