# Practical 13 — Palindrome number

## Aim
Develop a RAPTOR flowchart for palindrome number.

Nonnegative integers are checked; negative integers are not palindromes under this definition.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT n (prompt: "Enter n")
    IF n < 0 THEN
        OUTPUT "Not a palindrome"
    ELSE
        temp <- n
        reverse_num <- 0
        LOOP (exit when temp = 0)
            digit <- temp mod 10
            reverse_num <- reverse_num * 10 + digit
            temp <- floor(temp / 10)
        END LOOP
        IF reverse_num = n THEN
            OUTPUT "Palindrome"
        ELSE
            OUTPUT "Not a palindrome"
        END IF
    END IF
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `palindrome.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 1221

Expected console output:
Palindrome
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
