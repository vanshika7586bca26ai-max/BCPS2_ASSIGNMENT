# Practical 14 — Reverse a number

## Aim
Develop a RAPTOR flowchart for reverse a number.

Input an integer; leading zeros of the reversed number are omitted.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT n (prompt: "Enter n")
    temp <- abs(n)
    reverse_num <- 0
    LOOP (exit when temp = 0)
        digit <- temp mod 10
        reverse_num <- reverse_num * 10 + digit
        temp <- floor(temp / 10)
    END LOOP
    IF n < 0 THEN
        reverse_num <- 0 - reverse_num
    END IF
    OUTPUT reverse_num
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `reverse_number.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): -1230

Expected console output:
-321
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
