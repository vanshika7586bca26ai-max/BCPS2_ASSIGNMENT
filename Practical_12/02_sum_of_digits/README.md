# Practical 12 — Sum of digits

## Aim
Develop a RAPTOR flowchart for sum of digits.

Input an integer; negative sign is ignored.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT n (prompt: "Enter n")
    temp <- abs(n)
    total <- 0
    LOOP (exit when temp = 0)
        digit <- temp mod 10
        total <- total + digit
        temp <- floor(temp / 10)
    END LOOP
    OUTPUT total
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `sum_of_digits.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 583

Expected console output:
16
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
