# Practical 13 — Armstrong number

## Aim
Develop a RAPTOR flowchart for armstrong number.

General definition: sum of each digit raised to the number of digits. Zero is Armstrong.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT n (prompt: "Enter n")
    IF n < 0 THEN
        OUTPUT "Not an Armstrong number"
    ELSE
        temp <- n
        digits <- 0
        LOOP (exit when temp = 0)
            digits <- digits + 1
            temp <- floor(temp / 10)
        END LOOP
        IF digits = 0 THEN
            digits <- 1
        END IF
        temp <- n
        total <- 0
        LOOP (exit when temp = 0)
            digit <- temp mod 10
            total <- total + digit ^ digits
            temp <- floor(temp / 10)
        END LOOP
        IF total = n THEN
            OUTPUT "Armstrong number"
        ELSE
            OUTPUT "Not an Armstrong number"
        END IF
    END IF
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `armstrong.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 9474

Expected console output:
Armstrong number
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
