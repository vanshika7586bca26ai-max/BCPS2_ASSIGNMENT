# Practical 15 — ATM operations

## Aim
Develop a RAPTOR flowchart for atm operations.

Simulated ATM only; no PIN, bank connection, or persistence. Menu repeats until Exit. Amounts must be positive.

## Flowchart

![Flowchart](flowchart.svg)

## Pseudocode / RAPTOR construction

```text
START
    INPUT balance (prompt: "Enter initial balance")
    IF balance < 0 THEN
        OUTPUT "Invalid initial balance"
    ELSE
        choice <- 0
        LOOP (exit when choice = 4)
            OUTPUT "1. Balance inquiry"
            OUTPUT "2. Withdrawal"
            OUTPUT "3. Deposit"
            OUTPUT "4. Exit"
            INPUT choice (prompt: "Enter menu choice")
            IF choice = 1 THEN
                OUTPUT balance
            ELSE
                IF choice = 2 THEN
                    INPUT amount (prompt: "Enter withdrawal amount")
                    IF amount > 0 and amount <= balance THEN
                        balance <- balance - amount
                        OUTPUT "Withdrawal successful"
                        OUTPUT balance
                    ELSE
                        OUTPUT "Invalid amount or insufficient balance"
                    END IF
                ELSE
                    IF choice = 3 THEN
                        INPUT amount (prompt: "Enter deposit amount")
                        IF amount > 0 THEN
                            balance <- balance + amount
                            OUTPUT "Deposit successful"
                            OUTPUT balance
                        ELSE
                            OUTPUT "Invalid deposit amount"
                        END IF
                    ELSE
                        IF choice = 4 THEN
                            OUTPUT "Thank you"
                        ELSE
                            OUTPUT "Invalid choice"
                        END IF
                    END IF
                END IF
            END IF
        END LOOP
    END IF
END
```

Each INPUT, assignment and OUTPUT line is a separate symbol. For an IF, insert a Selection with its condition and place the THEN and ELSE symbols on the Yes and No branches. For LOOP, insert a Loop and enter the stated exit condition, putting the body on the No/continue path after the condition. Leave the Yes path to exit. Save as `atm_simulation.rap` in RAPTOR and execute.

## Sample test

```text
Inputs (in order): 1000, 1, 2, 300, 3, 500, 4

Expected console output:
1. Balance inquiry
2. Withdrawal
3. Deposit
4. Exit
1000
1. Balance inquiry
2. Withdrawal
3. Deposit
4. Exit
Withdrawal successful
700
1. Balance inquiry
2. Withdrawal
3. Deposit
4. Exit
Deposit successful
1200
1. Balance inquiry
2. Withdrawal
3. Deposit
4. Exit
Thank you
```

The sample was checked with a separate logic interpreter, not with RAPTOR.
