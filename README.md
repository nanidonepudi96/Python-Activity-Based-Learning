# Python Activity-Based Learning

**Programming Practical / Laboratory Record**

| | |
|---|---|
| **Student Name** | Donepudi Charan |
| **Roll Number** | 26000479 |
| **Year / Semester** | 1 |
| **Subject** | Python |
| **Branch** | CSE |

Ten easy case studies were selected from the *Python Activity-Based Learning* list and solved using only the assigned syllabus: computational thinking, algorithms, flowcharts, pseudocode, variables, data types, operators, conditional statements, loops, strings, pattern generation, lists, nested lists, tuples and tuple unpacking.

A printable version of this record is available as [`Python_Activity_Based_Learning.pdf`](Python_Activity_Based_Learning.pdf).

## Repository structure

```text
Python-Activity-Based-Learning/
|-- README.md
|-- Python_Activity_Based_Learning.pdf
|-- programs/                 # 10 runnable Python programs
|-- images/
|   |-- flowcharts/           # 10 flowcharts (PNG)
|   `-- outputs/              # terminal output screenshots (PNG)
```

## How to run

```bash
python programs/p01_electricity_billing.py
```

## Index of problems

| No. | Problem | Activity Case | Concepts | Program |
|---|---|---|---|---|
| 1 | [Progressive Electricity Billing](#problem-1---progressive-electricity-billing) | 2 | Variables, arithmetic operators, if / elif / else | [`p01_electricity_billing.py`](programs/p01_electricity_billing.py) |
| 2 | [Employee Payroll and Deduction Analysis](#problem-2---employee-payroll-and-deduction-analysis) | 4 | Variables, data types (float), operators, progressive conditions | [`p02_employee_payroll.py`](programs/p02_employee_payroll.py) |
| 3 | [Retail Billing with Discount Rules](#problem-3---retail-billing-with-discount-rules) | 7 | Lists, while loop, parallel lists, conditional discount | [`p03_retail_billing.py`](programs/p03_retail_billing.py) |
| 4 | [Attendance Recovery Computation](#problem-4---attendance-recovery-computation) | 12 | Input validation, percentage calculation, while loop | [`p04_attendance_recovery.py`](programs/p04_attendance_recovery.py) |
| 5 | [ATM Transaction Sequence Simulation](#problem-5---atm-transaction-sequence-simulation) | 13 | While loop, strings, boolean conditions, counters | [`p05_atm_transactions.py`](programs/p05_atm_transactions.py) |
| 6 | [Hollow Diamond Pattern Generator](#problem-6---hollow-diamond-pattern-generator) | 27 | Pattern generation, while loop, string repetition, validation | [`p06_hollow_diamond.py`](programs/p06_hollow_diamond.py) |
| 7 | [Password Policy Validation Engine](#problem-7---password-policy-validation-engine) | 29 | Strings, for loop over characters, string methods, lists | [`p07_password_validation.py`](programs/p07_password_validation.py) |
| 8 | [Text Compression Using Character Runs](#problem-8---text-compression-using-character-runs) | 35 | Strings, indexing, while loop, string concatenation | [`p08_run_length_encoding.py`](programs/p08_run_length_encoding.py) |
| 9 | [Student Marks Matrix Analysis](#problem-9---student-marks-matrix-analysis) | 42 | Nested lists, nested loops, row/column statistics | [`p09_marks_matrix.py`](programs/p09_marks_matrix.py) |
| 10 | [Tuple-Based Product Catalogue Audit](#problem-10---tuple-based-product-catalogue-audit) | 49 | Tuples, tuple unpacking, list of tuples, for loop | [`p10_product_catalogue_audit.py`](programs/p10_product_catalogue_audit.py) |

---

## Problem 1 - Progressive Electricity Billing

*Activity case study 2*

### 1. Problem Statement

A power distribution company charges household customers using progressive slabs. Write a Python program that reads the number of units consumed in one month and calculates the electricity bill.

Energy charge: the first 100 units cost Rs. 3.00 per unit, the next 100 units (101 to 200) cost Rs. 5.00 per unit, and every unit above 200 costs Rs. 7.00. A fixed charge of Rs. 50.00 is added to every bill. A 5% surcharge on the energy charge applies if more than 200 units are consumed, and a 5% rebate on the energy charge applies if 100 units or fewer are consumed.

The program must display the energy charge, fixed charge, surcharge, rebate and the total bill. Negative units are invalid and must be reported.

### 2. Objective

- To apply if / elif / else statements for slab-based (progressive) calculations.
- To use arithmetic operators and variables to build a bill step by step.
- To display formatted output with two decimal places.

### 3. Assumptions

- The user enters a whole number for the units consumed (integer input).
- Valid input is any integer greater than or equal to 0; a negative value is reported as invalid.
- Slab rates, fixed charge, surcharge and rebate are fixed as given in the problem statement.
- One billing month is processed per run (months can be compared by running the program again).

### 4. Flowchart

![Flowchart - Problem 1](images/flowcharts/p01_flowchart.png)

*Figure: Flowchart - Problem 1*

### 5. Algorithm

1. Start.
2. Read units.
3. If units < 0, display "Invalid input" and go to step 12.
4. If units <= 100, energy = units x 3.
5. Else if units <= 200, energy = 300 + (units - 100) x 5.
6. Else energy = 800 + (units - 200) x 7.
7. Set fixed = 50, surcharge = 0 and rebate = 0.
8. If units > 200, surcharge = 5% of energy.
9. Else if units <= 100, rebate = 5% of energy.
10. Calculate total = energy + fixed + surcharge - rebate.
11. Display energy, fixed, surcharge, rebate and total.
12. Stop.

### 6. Pseudocode

```text
BEGIN
    READ units
    IF units < 0 THEN
        DISPLAY "Invalid input"
    ELSE
        IF units <= 100 THEN
            energy <- units * 3
        ELSE IF units <= 200 THEN
            energy <- 300 + (units - 100) * 5
        ELSE
            energy <- 800 + (units - 200) * 7
        END IF
        fixed <- 50 ; surcharge <- 0 ; rebate <- 0
        IF units > 200 THEN
            surcharge <- 5% of energy
        ELSE IF units <= 100 THEN
            rebate <- 5% of energy
        END IF
        total <- energy + fixed + surcharge - rebate
        DISPLAY energy, fixed, surcharge, rebate, total
    END IF
END
```

### 7. Working Python Code

```python
# Problem 1: Progressive Electricity Billing
units = int(input("Enter units consumed: "))

if units < 0:
    print("Invalid input: units cannot be negative.")
else:
    # Progressive slab calculation
    if units <= 100:
        energy = units * 3.0
    elif units <= 200:
        energy = 100 * 3.0 + (units - 100) * 5.0
    else:
        energy = 100 * 3.0 + 100 * 5.0 + (units - 200) * 7.0

    fixed = 50.0
    surcharge = 0.0
    rebate = 0.0

    if units > 200:
        surcharge = 0.05 * energy      # 5% surcharge for heavy usage
    elif units <= 100:
        rebate = 0.05 * energy         # 5% rebate for low usage

    total = energy + fixed + surcharge - rebate

    print("------ ELECTRICITY BILL ------")
    print(f"Units consumed : {units}")
    print(f"Energy charge  : Rs. {energy:.2f}")
    print(f"Fixed charge   : Rs. {fixed:.2f}")
    print(f"Surcharge      : Rs. {surcharge:.2f}")
    print(f"Rebate         : Rs. {rebate:.2f}")
    print(f"Total bill     : Rs. {total:.2f}")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (low usage) | units = 80 | Energy charge = 240.00<br>Rebate = 12.00<br>Total bill = 278.00 | Energy charge : Rs. 240.00<br>Rebate : Rs. 12.00<br>Total bill : Rs. 278.00 | PASS |
| 2. Boundary (200 units) | units = 200 | Energy charge = 800.00<br>Surcharge = 0.00<br>Total bill = 850.00 | Energy charge : Rs. 800.00<br>Surcharge : Rs. 0.00<br>Total bill : Rs. 850.00 | PASS |
| 3. Special (high usage) | units = 250 | Energy charge = 1150.00<br>Surcharge = 57.50<br>Total bill = 1257.50 | Energy charge : Rs. 1150.00<br>Surcharge : Rs. 57.50<br>Total bill : Rs. 1257.50 | PASS |
| 4. Invalid input | units = -5 | Message 'Invalid input' | Invalid input: units cannot be negative. | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (low usage)**

![Output Screenshot - Problem 1 (Test Case 1)](images/outputs/p01_tc1.png)

*Figure: Output Screenshot - Problem 1 (Test Case 1)*

**Test case 2 - Boundary (200 units)**

![Output Screenshot - Problem 1 (Test Case 2)](images/outputs/p01_tc2.png)

*Figure: Output Screenshot - Problem 1 (Test Case 2)*

**Test case 3 - Special (high usage)**

![Output Screenshot - Problem 1 (Test Case 3)](images/outputs/p01_tc3.png)

*Figure: Output Screenshot - Problem 1 (Test Case 3)*

**Test case 4 - Invalid input**

![Output Screenshot - Problem 1 (Test Case 4)](images/outputs/p01_tc4.png)

*Figure: Output Screenshot - Problem 1 (Test Case 4)*

### 10. Conclusion

The program calculates an electricity bill using three progressive slabs, a fixed charge and a usage-based surcharge or rebate. It demonstrates if / elif / else decision making and arithmetic operators, and all four test cases produced the expected bills, so the objective was achieved.

---

## Problem 2 - Employee Payroll and Deduction Analysis

*Activity case study 4*

### 1. Problem Statement

A company pays its employees a basic pay together with allowances, overtime and an incentive. Write a Python program that reads the basic pay, the overtime hours and the incentive amount of an employee and prepares a salary statement.

House Rent Allowance (HRA) is 20% of basic pay and Dearness Allowance (DA) is 10% of basic pay. Overtime is paid at Rs. 200 per hour. Gross salary = basic + HRA + DA + overtime pay + incentive. Provident Fund (PF) is 12% of basic pay. Income tax is progressive on the gross salary: nil up to Rs. 25,000; 5% on the part between Rs. 25,000 and Rs. 50,000; and Rs. 1,250 plus 10% on the part above Rs. 50,000.

Display a neatly formatted salary statement showing every earning, every deduction and the net salary.

### 2. Objective

- To use variables and the float data type for money calculations.
- To implement progressive (slab-wise) deductions using if / elif / else.
- To produce a formatted, aligned report using f-strings.

### 3. Assumptions

- Basic pay, overtime hours and incentive are non-negative numbers (decimal values are allowed).
- Allowance percentages, overtime rate, PF rate and tax slabs are fixed as given in the statement.
- Tax is calculated on gross salary and PF is calculated on basic pay only.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

![Flowchart - Problem 2](images/flowcharts/p02_flowchart.png)

*Figure: Flowchart - Problem 2*

### 5. Algorithm

1. Start.
2. Read basic, overtime_hours and incentive.
3. Calculate hra = 20% of basic and da = 10% of basic.
4. Calculate overtime_pay = overtime_hours x 200.
5. Calculate gross = basic + hra + da + overtime_pay + incentive.
6. Calculate pf = 12% of basic.
7. If gross <= 25000, tax = 0.
8. Else if gross <= 50000, tax = (gross - 25000) x 5%.
9. Else tax = 1250 + (gross - 50000) x 10%.
10. Calculate total_deduction = pf + tax.
11. Calculate net = gross - total_deduction.
12. Display the salary statement.
13. Stop.

### 6. Pseudocode

```text
BEGIN
    READ basic, overtime_hours, incentive
    hra <- 0.20 * basic
    da <- 0.10 * basic
    overtime_pay <- overtime_hours * 200
    gross <- basic + hra + da + overtime_pay + incentive
    pf <- 0.12 * basic
    IF gross <= 25000 THEN
        tax <- 0
    ELSE IF gross <= 50000 THEN
        tax <- (gross - 25000) * 0.05
    ELSE
        tax <- 1250 + (gross - 50000) * 0.10
    END IF
    total_deduction <- pf + tax
    net <- gross - total_deduction
    DISPLAY salary statement
END
```

### 7. Working Python Code

```python
# Problem 2: Employee Payroll and Deduction Analysis
basic = float(input("Enter basic pay: "))
overtime_hours = float(input("Enter overtime hours: "))
incentive = float(input("Enter incentive amount: "))

# Earnings
hra = 0.20 * basic
da = 0.10 * basic
overtime_pay = overtime_hours * 200
gross = basic + hra + da + overtime_pay + incentive

# Deductions
pf = 0.12 * basic
if gross <= 25000:
    tax = 0.0
elif gross <= 50000:
    tax = (gross - 25000) * 0.05
else:
    tax = 1250 + (gross - 50000) * 0.10

total_deduction = pf + tax
net = gross - total_deduction

print("========== SALARY STATEMENT ==========")
print(f"Basic pay        : {basic:>12.2f}")
print(f"HRA (20%)        : {hra:>12.2f}")
print(f"DA (10%)         : {da:>12.2f}")
print(f"Overtime pay     : {overtime_pay:>12.2f}")
print(f"Incentive        : {incentive:>12.2f}")
print("--------------------------------------")
print(f"Gross salary     : {gross:>12.2f}")
print(f"PF deduction     : {pf:>12.2f}")
print(f"Income tax       : {tax:>12.2f}")
print(f"Total deduction  : {total_deduction:>12.2f}")
print("--------------------------------------")
print(f"Net salary       : {net:>12.2f}")
print("======================================")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (5% slab) | basic = 20000<br>overtime = 10 h<br>incentive = 2000 | Gross salary = 30000.00<br>Income tax = 250.00<br>Net salary = 27350.00 | Gross salary : 30000.00<br>Income tax : 250.00<br>Net salary : 27350.00 | PASS |
| 2. Low salary (no tax) | basic = 10000<br>overtime = 0 h<br>incentive = 0 | Gross salary = 13000.00<br>Income tax = 0.00<br>Net salary = 11800.00 | Gross salary : 13000.00<br>Income tax : 0.00<br>Net salary : 11800.00 | PASS |
| 3. Boundary (gross = 50000) | basic = 30000<br>overtime = 20 h<br>incentive = 7000 | Gross salary = 50000.00<br>Income tax = 1250.00<br>Net salary = 45150.00 | Gross salary : 50000.00<br>Income tax : 1250.00<br>Net salary : 45150.00 | PASS |
| 4. High salary (10% slab) | basic = 40000<br>overtime = 20 h<br>incentive = 5000 | Gross salary = 61000.00<br>Income tax = 2350.00<br>Net salary = 53850.00 | Gross salary : 61000.00<br>Income tax : 2350.00<br>Net salary : 53850.00 | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (5% slab)**

![Output Screenshot - Problem 2 (Test Case 1)](images/outputs/p02_tc1.png)

*Figure: Output Screenshot - Problem 2 (Test Case 1)*

**Test case 2 - Low salary (no tax)**

![Output Screenshot - Problem 2 (Test Case 2)](images/outputs/p02_tc2.png)

*Figure: Output Screenshot - Problem 2 (Test Case 2)*

**Test case 3 - Boundary (gross = 50000)**

![Output Screenshot - Problem 2 (Test Case 3)](images/outputs/p02_tc3.png)

*Figure: Output Screenshot - Problem 2 (Test Case 3)*

**Test case 4 - High salary (10% slab)**

![Output Screenshot - Problem 2 (Test Case 4)](images/outputs/p02_tc4.png)

*Figure: Output Screenshot - Problem 2 (Test Case 4)*

### 10. Conclusion

The program computes earnings, a flat PF deduction and a progressive income tax, then prints a formatted salary statement. It demonstrates float variables, operators and slab-wise conditional statements. The normal, boundary and high-salary cases matched the hand-calculated results, so the objective was achieved.

---

## Problem 3 - Retail Billing with Discount Rules

*Activity case study 7*

### 1. Problem Statement

A retail shop wants a billing program. The program reads the number of items purchased and then, for each item, its name, unit price and quantity. These values are stored in three lists (names, prices and quantities).

The program prints an itemised invoice with the amount of each item. If the subtotal is Rs. 2,000 or more, a discount of 10% of the subtotal is given, but the discount can never exceed Rs. 500. GST at 18% is then charged on the discounted amount.

Display the subtotal, discount, GST and the final total amount.

### 2. Objective

- To store related data in parallel lists and process it with a while loop.
- To apply a threshold discount with a maximum concession limit using conditional statements.
- To generate an aligned, itemised invoice.

### 3. Assumptions

- The number of items is a positive integer; each price is a positive number and each quantity a positive integer.
- Item names are single words or short text without special formatting.
- A single GST rate of 18% applies to all products.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

![Flowchart - Problem 3](images/flowcharts/p03_flowchart.png)

*Figure: Flowchart - Problem 3*

### 5. Algorithm

1. Start.
2. Read the number of items n.
3. Create empty lists names, prices and quantities and set i = 0.
4. While i < n: read the name, price and quantity, append them to the lists and increase i by 1.
5. Display the invoice header; set subtotal = 0 and i = 0.
6. While i < n: amount = price x quantity; subtotal = subtotal + amount; display the item row; i = i + 1.
7. If subtotal >= 2000, discount = 10% of subtotal; otherwise discount = 0.
8. If discount > 500, set discount = 500.
9. Calculate taxable = subtotal - discount.
10. Calculate gst = 18% of taxable and total = taxable + gst.
11. Display subtotal, discount, GST and total.
12. Stop.

### 6. Pseudocode

```text
BEGIN
    READ n
    CREATE empty lists names, prices, quantities
    i <- 0
    WHILE i < n DO
        READ name, price, quantity
        APPEND them to the three lists
        i <- i + 1
    END WHILE
    DISPLAY invoice header
    subtotal <- 0 ; i <- 0
    WHILE i < n DO
        amount <- prices[i] * quantities[i]
        subtotal <- subtotal + amount
        DISPLAY item row
        i <- i + 1
    END WHILE
    IF subtotal >= 2000 THEN
        discount <- 0.10 * subtotal
    ELSE
        discount <- 0
    END IF
    IF discount > 500 THEN
        discount <- 500
    END IF
    taxable <- subtotal - discount
    gst <- 0.18 * taxable
    total <- taxable + gst
    DISPLAY subtotal, discount, gst, total
END
```

### 7. Working Python Code

```python
# Problem 3: Retail Billing with Discount Rules
n = int(input("Enter number of items: "))

names = []
prices = []
quantities = []

# Read all items into three parallel lists
i = 0
while i < n:
    names.append(input(f"Item {i + 1} name: "))
    prices.append(float(input("  Price (Rs.): ")))
    quantities.append(int(input("  Quantity: ")))
    i = i + 1

# Print itemised invoice
print("----------------- INVOICE -----------------")
print(f"{'Item':<12}{'Price':>10}{'Qty':>6}{'Amount':>12}")
subtotal = 0.0
i = 0
while i < n:
    amount = prices[i] * quantities[i]
    subtotal = subtotal + amount
    print(f"{names[i]:<12}{prices[i]:>10.2f}{quantities[i]:>6}{amount:>12.2f}")
    i = i + 1

# Threshold discount with a maximum limit of Rs. 500
if subtotal >= 2000:
    discount = subtotal * 0.10
else:
    discount = 0.0
if discount > 500:
    discount = 500.0

taxable = subtotal - discount
gst = taxable * 0.18
total = taxable + gst

print("-" * 40)
print(f"{'Subtotal':<28}{subtotal:>12.2f}")
print(f"{'Discount':<28}{discount:>12.2f}")
print(f"{'GST (18%)':<28}{gst:>12.2f}")
print(f"{'Total Amount':<28}{total:>12.2f}")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (no discount) | n = 2<br>Rice 60 x 10<br>Oil 150 x 2 | Subtotal = 900.00<br>Discount = 0.00<br>Total Amount = 1062.00 | Subtotal 900.00<br>Discount 0.00<br>Total Amount 1062.00 | PASS |
| 2. Boundary (subtotal = 2000) | n = 1<br>Book 1000 x 2 | Subtotal = 2000.00<br>Discount = 200.00<br>Total Amount = 2124.00 | Subtotal 2000.00<br>Discount 200.00<br>Total Amount 2124.00 | PASS |
| 3. 10% discount | n = 1<br>Bag 1500 x 2 | Subtotal = 3000.00<br>Discount = 300.00<br>Total Amount = 3186.00 | Subtotal 3000.00<br>Discount 300.00<br>Total Amount 3186.00 | PASS |
| 4. Special (discount capped) | n = 1<br>Shoes 4000 x 2 | Subtotal = 8000.00<br>Discount = 500.00<br>Total Amount = 8850.00 | Subtotal 8000.00<br>Discount 500.00<br>Total Amount 8850.00 | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (no discount)**

![Output Screenshot - Problem 3 (Test Case 1)](images/outputs/p03_tc1.png)

*Figure: Output Screenshot - Problem 3 (Test Case 1)*

**Test case 2 - Boundary (subtotal = 2000)**

![Output Screenshot - Problem 3 (Test Case 2)](images/outputs/p03_tc2.png)

*Figure: Output Screenshot - Problem 3 (Test Case 2)*

**Test case 3 - 10% discount**

![Output Screenshot - Problem 3 (Test Case 3)](images/outputs/p03_tc3.png)

*Figure: Output Screenshot - Problem 3 (Test Case 3)*

**Test case 4 - Special (discount capped)**

![Output Screenshot - Problem 3 (Test Case 4)](images/outputs/p03_tc4.png)

*Figure: Output Screenshot - Problem 3 (Test Case 4)*

### 10. Conclusion

The program stores item details in parallel lists, prints an itemised invoice and applies a threshold discount that is limited to Rs. 500 before adding GST. It demonstrates lists, while loops and conditional statements. All test cases, including the capped-discount case, matched the expected totals.

---

## Problem 4 - Attendance Recovery Computation

*Activity case study 12*

### 1. Problem Statement

A college requires a minimum attendance percentage for a student to be eligible for the examination. Write a Python program that reads the total number of classes held, the number of classes attended by the student and the required attendance percentage.

The program calculates the current attendance percentage. If the student already meets the requirement, it displays that the student is eligible. Otherwise it determines the minimum number of consecutive future classes that the student must attend (assuming the student attends every one of them) to reach the required percentage, and displays that number together with the resulting attendance percentage.

Invalid data (no classes held, attended more than held, negative attendance, or a required percentage outside the range 1 to 99) must be reported.

### 2. Objective

- To validate input values using a compound condition (logical operators).
- To use a while loop that repeats until a target condition is satisfied.
- To calculate and display percentages with formatted output.

### 3. Assumptions

- Classes held and classes attended are integers; the required percentage may be a decimal value.
- Valid input: held > 0, 0 <= attended <= held and 0 < required < 100.
- In the future scenario the student attends every upcoming class consecutively and each class is also counted as held.
- Invalid input is reported with a message and the program ends.

### 4. Flowchart

![Flowchart - Problem 4](images/flowcharts/p04_flowchart.png)

*Figure: Flowchart - Problem 4*

### 5. Algorithm

1. Start.
2. Read held, attended and required.
3. Set valid = (held > 0) and (attended >= 0) and (attended <= held) and (0 < required < 100).
4. If valid is false, display "Invalid input" and stop.
5. Calculate percentage = attended x 100 / held.
6. Display the current percentage.
7. If percentage >= required, display ELIGIBLE and stop.
8. Set extra = 0 and new_pct = percentage.
9. While new_pct < required: extra = extra + 1 and new_pct = (attended + extra) x 100 / (held + extra).
10. Display extra and new_pct.
11. Stop.

### 6. Pseudocode

```text
BEGIN
    READ held, attended, required
    valid <- held > 0 AND attended >= 0 AND attended <= held
             AND required > 0 AND required < 100
    IF valid is false THEN
        DISPLAY "Invalid input"
    ELSE
        percentage <- attended * 100 / held
        DISPLAY percentage
        IF percentage >= required THEN
            DISPLAY "ELIGIBLE"
        ELSE
            extra <- 0
            new_pct <- percentage
            WHILE new_pct < required DO
                extra <- extra + 1
                new_pct <- (attended + extra) * 100 / (held + extra)
            END WHILE
            DISPLAY extra, new_pct
        END IF
    END IF
END
```

### 7. Working Python Code

```python
# Problem 4: Attendance Recovery Computation
held = int(input("Enter total classes held: "))
attended = int(input("Enter classes attended: "))
required = float(input("Enter required attendance percentage (1-99): "))

valid = held > 0 and attended >= 0 and attended <= held and required > 0 and required < 100

if valid:
    percentage = attended * 100 / held
    print(f"Current attendance : {percentage:.2f}%")

    if percentage >= required:
        print("Status : ELIGIBLE (no extra classes needed)")
    else:
        extra = 0
        new_pct = percentage
        # Attend one more class at a time until the target is reached
        while new_pct < required:
            extra = extra + 1
            new_pct = (attended + extra) * 100 / (held + extra)
        print("Status : NOT ELIGIBLE at present")
        print(f"Classes to attend consecutively : {extra}")
        print(f"Attendance after that : {new_pct:.2f}%")
else:
    print("Invalid input: please check the values entered.")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (needs recovery) | held = 40<br>attended = 24<br>required = 75 | Current attendance = 60.00%<br>Classes to attend = 24<br>Attendance after = 75.00% | Current attendance : 60.00%<br>Classes to attend consecutively : 24<br>Attendance after that : 75.00% | PASS |
| 2. Already eligible | held = 20<br>attended = 18<br>required = 75 | Current attendance = 90.00%<br>Status = ELIGIBLE (no extra | Current attendance : 90.00%<br>Status : ELIGIBLE (no extra classes needed) | PASS |
| 3. Boundary (exactly 75%) | held = 40<br>attended = 30<br>required = 75 | Current attendance = 75.00%<br>Status = ELIGIBLE (no extra | Current attendance : 75.00%<br>Status : ELIGIBLE (no extra classes needed) | PASS |
| 4. Invalid input | held = 40<br>attended = 50<br>required = 75 | Message 'Invalid input' | Invalid input: please check the values entered. | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (needs recovery)**

![Output Screenshot - Problem 4 (Test Case 1)](images/outputs/p04_tc1.png)

*Figure: Output Screenshot - Problem 4 (Test Case 1)*

**Test case 2 - Already eligible**

![Output Screenshot - Problem 4 (Test Case 2)](images/outputs/p04_tc2.png)

*Figure: Output Screenshot - Problem 4 (Test Case 2)*

**Test case 3 - Boundary (exactly 75%)**

![Output Screenshot - Problem 4 (Test Case 3)](images/outputs/p04_tc3.png)

*Figure: Output Screenshot - Problem 4 (Test Case 3)*

**Test case 4 - Invalid input**

![Output Screenshot - Problem 4 (Test Case 4)](images/outputs/p04_tc4.png)

*Figure: Output Screenshot - Problem 4 (Test Case 4)*

### 10. Conclusion

The program validates the entered data, computes the current attendance and uses a while loop to find the minimum number of consecutive classes needed to reach the required percentage. It demonstrates logical operators and loop control. The recovery case (24 classes for 60% to 75%) and the boundary case agreed with manual calculation, so the objective was achieved.

---

## Problem 5 - ATM Transaction Sequence Simulation

*Activity case study 13*

### 1. Problem Statement

Write a Python program to simulate a sequence of ATM transactions. The program reads the opening balance and the number of transactions. For each transaction it reads the type (D for deposit, W for withdrawal) and the amount.

A deposit is valid if the amount is greater than zero. A withdrawal is valid if the amount is greater than zero, does not exceed the per-transaction limit of Rs. 2,000 and does not exceed the current balance. Any other transaction (invalid type, invalid amount, limit exceeded or insufficient balance) is rejected.

After processing all transactions, display the number of accepted deposits, accepted withdrawals, rejected transactions and the final balance.

### 2. Objective

- To use a while loop to process a sequence of repeated inputs.
- To combine string comparison with relational and logical operators in conditions.
- To maintain counters and a running balance while rejecting invalid operations.

### 3. Assumptions

- The opening balance is a non-negative number and the number of transactions is a non-negative integer.
- The transaction type is entered as a letter; lower-case letters are accepted because the input is converted to upper case.
- The withdrawal limit is fixed at Rs. 2,000 per transaction.
- Amounts are entered as numbers (a negative or zero amount is treated as an invalid transaction).

### 4. Flowchart

![Flowchart - Problem 5](images/flowcharts/p05_flowchart.png)

*Figure: Flowchart - Problem 5*

### 5. Algorithm

1. Start.
2. Read balance and the number of transactions n.
3. Set deposits = withdrawals = rejected = 0 and i = 0.
4. While i < n, repeat steps 5 to 11.
5. Read kind (converted to upper case) and amount.
6. Set valid_deposit = (kind is D and amount > 0).
7. Set valid_withdrawal = (kind is W and amount > 0 and amount <= 2000 and amount <= balance).
8. If valid_deposit: balance = balance + amount and deposits = deposits + 1.
9. Else if valid_withdrawal: balance = balance - amount and withdrawals = withdrawals + 1.
10. Otherwise rejected = rejected + 1.
11. Increase i by 1 and return to step 4.
12. Display deposits, withdrawals, rejected and the final balance.
13. Stop.

### 6. Pseudocode

```text
BEGIN
    READ balance, n
    deposits <- 0 ; withdrawals <- 0 ; rejected <- 0 ; i <- 0
    WHILE i < n DO
        READ kind, amount
        valid_deposit <- (kind = "D") AND (amount > 0)
        valid_withdrawal <- (kind = "W") AND (amount > 0)
                            AND (amount <= 2000) AND (amount <= balance)
        IF valid_deposit THEN
            balance <- balance + amount
            deposits <- deposits + 1
        ELSE IF valid_withdrawal THEN
            balance <- balance - amount
            withdrawals <- withdrawals + 1
        ELSE
            rejected <- rejected + 1
        END IF
        i <- i + 1
    END WHILE
    DISPLAY deposits, withdrawals, rejected, balance
END
```

### 7. Working Python Code

```python
# Problem 5: ATM Transaction Sequence Simulation
balance = float(input("Enter opening balance: "))
n = int(input("Enter number of transactions: "))
LIMIT = 2000          # maximum withdrawal per transaction

deposits = 0
withdrawals = 0
rejected = 0

i = 0
while i < n:
    kind = input(f"Transaction {i + 1} - type (D/W): ").upper()
    amount = float(input("  Amount: "))

    valid_deposit = kind == "D" and amount > 0
    valid_withdrawal = kind == "W" and amount > 0 and amount <= LIMIT and amount <= balance

    if valid_deposit:
        balance = balance + amount
        deposits = deposits + 1
        print(f"  Deposit accepted. Balance = {balance:.2f}")
    elif valid_withdrawal:
        balance = balance - amount
        withdrawals = withdrawals + 1
        print(f"  Withdrawal accepted. Balance = {balance:.2f}")
    else:
        rejected = rejected + 1
        print("  Transaction rejected.")
    i = i + 1

print("------ TRANSACTION SUMMARY ------")
print(f"Accepted deposits     : {deposits}")
print(f"Accepted withdrawals  : {withdrawals}")
print(f"Rejected transactions : {rejected}")
print(f"Final balance         : {balance:.2f}")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (mixed) | balance = 5000, n = 3<br>D 1000<br>W 2500<br>W 1500 | Accepted deposits = 1<br>Accepted withdrawals = 1<br>Rejected transactions = 1<br>Final balance = 4500.00 | Accepted deposits : 1<br>Accepted withdrawals : 1<br>Rejected transactions : 1<br>Final balance : 4500.00 | PASS |
| 2. Invalid transactions | balance = 1000, n = 2<br>W 1500<br>D -50 | Rejected transactions = 2<br>Final balance = 1000.00 | Rejected transactions : 2<br>Final balance : 1000.00 | PASS |
| 3. Boundary (balance 0) | balance = 0, n = 2<br>D 500<br>W 500 | Accepted deposits = 1<br>Accepted withdrawals = 1<br>Final balance = 0.00 | Accepted deposits : 1<br>Accepted withdrawals : 1<br>Final balance : 0.00 | PASS |
| 4. Limit boundary + bad type | balance = 3000, n = 2<br>w 2000<br>X 100 | Accepted withdrawals = 1<br>Rejected transactions = 1<br>Final balance = 1000.00 | Accepted withdrawals : 1<br>Rejected transactions : 1<br>Final balance : 1000.00 | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (mixed)**

![Output Screenshot - Problem 5 (Test Case 1)](images/outputs/p05_tc1.png)

*Figure: Output Screenshot - Problem 5 (Test Case 1)*

**Test case 2 - Invalid transactions**

![Output Screenshot - Problem 5 (Test Case 2)](images/outputs/p05_tc2.png)

*Figure: Output Screenshot - Problem 5 (Test Case 2)*

**Test case 3 - Boundary (balance 0)**

![Output Screenshot - Problem 5 (Test Case 3)](images/outputs/p05_tc3.png)

*Figure: Output Screenshot - Problem 5 (Test Case 3)*

**Test case 4 - Limit boundary + bad type**

![Output Screenshot - Problem 5 (Test Case 4)](images/outputs/p05_tc4.png)

*Figure: Output Screenshot - Problem 5 (Test Case 4)*

### 10. Conclusion

The program simulates a sequence of deposits and withdrawals, enforces the withdrawal limit and balance rules, rejects invalid transactions and prints a summary. It demonstrates while loops, string comparison and logical operators. All four test cases, including the Rs. 2,000 limit boundary, behaved as expected.

---

## Problem 6 - Hollow Diamond Pattern Generator

*Activity case study 27*

### 1. Problem Statement

Write a Python program that prints a hollow diamond pattern made of asterisks (*). The user enters the size n of the diamond, which is the number of rows and also the width of the widest row.

The size must be an odd number between 3 and 15. If the size is invalid, the program must display an error message instead of the pattern. For a valid size the pattern must be symmetric and carefully aligned: only the boundary of the diamond is printed and the inside is left blank.

### 2. Objective

- To generate patterns using a loop together with string repetition and aligned spacing.
- To derive a row-wise formula for the number of leading and inner spaces.
- To validate a dimension using relational operators and the modulus operator.

### 3. Assumptions

- The user enters an integer value for n.
- Valid size: n is odd and 3 <= n <= 15; every other value is reported as an invalid dimension.
- The pattern uses only the character * and spaces, and is printed left-aligned in the terminal.
- Rows are numbered 0 to n - 1 and the middle row is row n // 2.

### 4. Flowchart

![Flowchart - Problem 6](images/flowcharts/p06_flowchart.png)

*Figure: Flowchart - Problem 6*

### 5. Algorithm

1. Start.
2. Read n.
3. If n is not odd or n < 3 or n > 15, display "Invalid dimension" and stop.
4. Set half = n // 2 and i = 0.
5. While i < n repeat steps 6 to 10.
6. Calculate d = half - |half - i| (distance of the row from the top or bottom tip).
7. Set lead = (half - d) blank spaces.
8. If d = 0, line = lead + "*"; otherwise line = lead + "*" + (2d - 1) blanks + "*".
9. Display line.
10. Increase i by 1.
11. Stop.

### 6. Pseudocode

```text
BEGIN
    READ n
    IF n is odd AND n >= 3 AND n <= 15 THEN
        half <- n DIV 2
        i <- 0
        WHILE i < n DO
            d <- half - ABS(half - i)
            lead <- (half - d) blank spaces
            IF d = 0 THEN
                line <- lead + "*"
            ELSE
                line <- lead + "*" + (2*d - 1) blank spaces + "*"
            END IF
            DISPLAY line
            i <- i + 1
        END WHILE
    ELSE
        DISPLAY "Invalid dimension"
    END IF
END
```

### 7. Working Python Code

```python
# Problem 6: Hollow Diamond Pattern Generator
n = int(input("Enter an odd number (3 to 15): "))

if n >= 3 and n <= 15 and n % 2 == 1:
    half = n // 2
    i = 0
    while i < n:
        d = half - abs(half - i)          # distance from the top/bottom tip
        lead = " " * (half - d)           # leading spaces for alignment
        if d == 0:
            line = lead + "*"             # tip rows have a single star
        else:
            line = lead + "*" + " " * (2 * d - 1) + "*"
        print(line)
        i = i + 1
else:
    print("Invalid dimension: enter an odd number between 3 and 15.")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (n = 5) | n = 5 | &nbsp;&nbsp;*<br>&nbsp;*&nbsp;*<br>*   *<br>&nbsp;*&nbsp;*<br>&nbsp;&nbsp;* | &nbsp;&nbsp;*<br>&nbsp;*&nbsp;*<br>*   *<br>&nbsp;*&nbsp;*<br>&nbsp;&nbsp;* | PASS |
| 2. Minimum size (n = 3) | n = 3 | &nbsp;*<br>* *<br>&nbsp;* | &nbsp;*<br>* *<br>&nbsp;* | PASS |
| 3. Invalid (even number) | n = 4 | Message 'Invalid dimension' | Invalid dimension: enter an odd number between 3 and 15. | PASS |
| 4. Invalid (out of range) | n = 20 | Message 'Invalid dimension' | Invalid dimension: enter an odd number between 3 and 15. | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (n = 5)**

![Output Screenshot - Problem 6 (Test Case 1)](images/outputs/p06_tc1.png)

*Figure: Output Screenshot - Problem 6 (Test Case 1)*

**Test case 2 - Minimum size (n = 3)**

![Output Screenshot - Problem 6 (Test Case 2)](images/outputs/p06_tc2.png)

*Figure: Output Screenshot - Problem 6 (Test Case 2)*

**Test case 3 - Invalid (even number)**

![Output Screenshot - Problem 6 (Test Case 3)](images/outputs/p06_tc3.png)

*Figure: Output Screenshot - Problem 6 (Test Case 3)*

**Test case 4 - Invalid (out of range)**

![Output Screenshot - Problem 6 (Test Case 4)](images/outputs/p06_tc4.png)

*Figure: Output Screenshot - Problem 6 (Test Case 4)*

### 10. Conclusion

The program prints a symmetric, hollow diamond by computing each row's distance from the tip and using string repetition for spacing, after validating the dimension. It demonstrates pattern generation with loops and conditions. The patterns for n = 3 and n = 5 were correctly aligned and invalid sizes were rejected.

---

## Problem 7 - Password Policy Validation Engine

*Activity case study 29*

### 1. Problem Statement

A website accepts a password only if it satisfies the following policy: (1) at least 8 characters long; (2) at least one uppercase letter; (3) at least one lowercase letter; (4) at least one digit; (5) at least one special character from @ # $ % & * !; and (6) it must not contain the word "password" in any letter case.

Write a Python program that reads a password and checks it against all rules. If every rule is satisfied, display that the password is STRONG. Otherwise display that it is WEAK and list every rule that failed, so that the user knows exactly what to correct.

### 2. Objective

- To traverse a string character by character using a for loop.
- To use string methods (isupper, islower, isdigit, lower) and the membership operator in.
- To collect messages in a list and report all failed conditions.

### 3. Assumptions

- The password is a single line of text without leading or trailing spaces.
- Special characters allowed by the policy are only @ # $ % & * !.
- The check for the word "password" ignores letter case.
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

![Flowchart - Problem 7](images/flowcharts/p07_flowchart.png)

*Figure: Flowchart - Problem 7*

### 5. Algorithm

1. Start.
2. Read the password.
3. Set has_upper, has_lower, has_digit and has_special to False; create empty list errors.
4. For each character ch in the password, set the matching flag (uppercase, lowercase, digit or special).
5. If length of password < 8, append a message to errors.
6. If has_upper is False, append a message.
7. If has_lower is False, append a message.
8. If has_digit is False, append a message.
9. If has_special is False, append a message.
10. If "password" occurs in the lower-case password, append a message.
11. If errors is empty, display STRONG.
12. Otherwise display WEAK and every message in errors.
13. Stop.

### 6. Pseudocode

```text
BEGIN
    READ password
    has_upper <- FALSE ; has_lower <- FALSE
    has_digit <- FALSE ; has_special <- FALSE
    errors <- empty list
    FOR EACH ch IN password DO
        IF ch is uppercase THEN has_upper <- TRUE
        ELSE IF ch is lowercase THEN has_lower <- TRUE
        ELSE IF ch is a digit THEN has_digit <- TRUE
        ELSE IF ch is one of "@#$%&*!" THEN has_special <- TRUE
        END IF
    END FOR
    IF length(password) < 8 THEN ADD "length" message to errors
    IF NOT has_upper THEN ADD "uppercase" message to errors
    IF NOT has_lower THEN ADD "lowercase" message to errors
    IF NOT has_digit THEN ADD "digit" message to errors
    IF NOT has_special THEN ADD "special" message to errors
    IF "password" occurs in lowercase(password) THEN ADD "word" message
    IF errors is empty THEN
        DISPLAY "STRONG"
    ELSE
        DISPLAY "WEAK"
        FOR EACH message IN errors DO DISPLAY message
    END IF
END
```

### 7. Working Python Code

```python
# Problem 7: Password Policy Validation Engine
password = input("Enter password: ")

has_upper = False
has_lower = False
has_digit = False
has_special = False
errors = []                      # list of failed-rule messages

# Examine every character of the password
for ch in password:
    if ch.isupper():
        has_upper = True
    elif ch.islower():
        has_lower = True
    elif ch.isdigit():
        has_digit = True
    elif ch in "@#$%&*!":
        has_special = True

# Check each rule and record the failures
if len(password) < 8:
    errors.append("Minimum 8 characters required")
if not has_upper:
    errors.append("At least one uppercase letter required")
if not has_lower:
    errors.append("At least one lowercase letter required")
if not has_digit:
    errors.append("At least one digit required")
if not has_special:
    errors.append("At least one special character (@#$%&*!) required")
if "password" in password.lower():
    errors.append("Must not contain the word 'password'")

if len(errors) == 0:
    print("Password is STRONG")
else:
    print("Password is WEAK")
    for message in errors:
        print("  - " + message)
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (strong) | Charan@2026 | Password is STRONG | Password is STRONG | PASS |
| 2. Boundary (length 8) | Abcdef1! | Password is STRONG | Password is STRONG | PASS |
| 3. Many failures | abc | WEAK = WEAK<br>Minimum 8 = Minimum 8 characters<br>uppercase = uppercase<br>digit = digit<br>special = special | Password is WEAK<br>- Minimum 8 characters required<br>- At least one uppercase letter required<br>- At least one digit required<br>- At least one special character (@#$%&*!) required | PASS |
| 4. Prohibited word | Password@123 | WEAK = WEAK<br>Must not = 'password' | Password is WEAK<br>- Must not contain the word 'password' | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (strong)**

![Output Screenshot - Problem 7 (Test Case 1)](images/outputs/p07_tc1.png)

*Figure: Output Screenshot - Problem 7 (Test Case 1)*

**Test case 2 - Boundary (length 8)**

![Output Screenshot - Problem 7 (Test Case 2)](images/outputs/p07_tc2.png)

*Figure: Output Screenshot - Problem 7 (Test Case 2)*

**Test case 3 - Many failures**

![Output Screenshot - Problem 7 (Test Case 3)](images/outputs/p07_tc3.png)

*Figure: Output Screenshot - Problem 7 (Test Case 3)*

**Test case 4 - Prohibited word**

![Output Screenshot - Problem 7 (Test Case 4)](images/outputs/p07_tc4.png)

*Figure: Output Screenshot - Problem 7 (Test Case 4)*

### 10. Conclusion

The program checks a password against six policy rules using a character-by-character loop and string methods, and it explains every failed rule from a list of messages. It demonstrates strings, the in operator and lists. Strong, boundary and weak passwords were classified correctly, so the objective was achieved.

---

## Problem 8 - Text Compression Using Character Runs

*Activity case study 35*

### 1. Problem Statement

Write a Python program that encodes a string by grouping consecutive repeated characters. Each group (run) is replaced by the character followed by the number of times it repeats consecutively. For example, "aaabbbcc" becomes "a3b3c2".

The program must display the original string, the encoded string and the length of both. It must also state whether the encoding is beneficial (encoded string shorter than the original) or not, since strings such as "abcd" become longer when encoded ("a1b1c1d1").

### 2. Objective

- To access characters of a string using indexes and compare neighbouring characters.
- To build a new string with concatenation and convert numbers to text using str().
- To compare lengths and decide whether a transformation is useful.

### 3. Assumptions

- The user enters a non-empty string.
- Letter case is significant, so 'A' and 'a' are different characters.
- Run lengths may have more than one digit (for example z10).
- The program assumes that the user enters valid input according to the problem statement.

### 4. Flowchart

![Flowchart - Problem 8](images/flowcharts/p08_flowchart.png)

*Figure: Flowchart - Problem 8*

### 5. Algorithm

1. Start.
2. Read the string text.
3. Set encoded = empty string, count = 1 and i = 1.
4. While i < length of text, repeat steps 5 to 7.
5. If text[i] equals text[i - 1], count = count + 1.
6. Otherwise append text[i - 1] and str(count) to encoded and set count = 1.
7. Increase i by 1.
8. Append the last character text[-1] and str(count) to encoded.
9. Display the original and encoded strings with their lengths.
10. If length of encoded < length of text, display "Compression is beneficial".
11. Otherwise display "Encoding is not beneficial".
12. Stop.

### 6. Pseudocode

```text
BEGIN
    READ text
    encoded <- "" ; count <- 1 ; i <- 1
    WHILE i < length(text) DO
        IF text[i] = text[i-1] THEN
            count <- count + 1
        ELSE
            encoded <- encoded + text[i-1] + TEXT(count)
            count <- 1
        END IF
        i <- i + 1
    END WHILE
    encoded <- encoded + text[last] + TEXT(count)
    DISPLAY text, length(text), encoded, length(encoded)
    IF length(encoded) < length(text) THEN
        DISPLAY "Compression is beneficial"
    ELSE
        DISPLAY "Encoding is not beneficial"
    END IF
END
```

### 7. Working Python Code

```python
# Problem 8: Text Compression Using Character Runs
text = input("Enter a non-empty string: ")

encoded = ""
count = 1
i = 1
while i < len(text):
    if text[i] == text[i - 1]:
        count = count + 1                       # same character: extend the run
    else:
        encoded = encoded + text[i - 1] + str(count)   # run ended: store it
        count = 1
    i = i + 1

# Store the final run
encoded = encoded + text[-1] + str(count)

print(f"Original string : {text} (length {len(text)})")
print(f"Encoded string  : {encoded} (length {len(encoded)})")

if len(encoded) < len(text):
    print("Compression is beneficial.")
else:
    print("Encoding is not beneficial.")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (beneficial) | aaabbbcc | Encoded string = a3b3c2 (length 6)<br>Compression = beneficial | Encoded string : a3b3c2 (length 6)<br>Compression is beneficial. | PASS |
| 2. Long run (two digits) | zzzzzzzzzz | Encoded string = z10 (length 3)<br>Compression = beneficial | Encoded string : z10 (length 3)<br>Compression is beneficial. | PASS |
| 3. Not beneficial | abcd | Encoded string = a1b1c1d1 (length 8)<br>Encoding = not beneficial | Encoded string : a1b1c1d1 (length 8)<br>Encoding is not beneficial. | PASS |
| 4. Boundary (1 character) | a | Encoded string = a1 (length 2)<br>Encoding = not beneficial | Encoded string : a1 (length 2)<br>Encoding is not beneficial. | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (beneficial)**

![Output Screenshot - Problem 8 (Test Case 1)](images/outputs/p08_tc1.png)

*Figure: Output Screenshot - Problem 8 (Test Case 1)*

**Test case 2 - Long run (two digits)**

![Output Screenshot - Problem 8 (Test Case 2)](images/outputs/p08_tc2.png)

*Figure: Output Screenshot - Problem 8 (Test Case 2)*

**Test case 3 - Not beneficial**

![Output Screenshot - Problem 8 (Test Case 3)](images/outputs/p08_tc3.png)

*Figure: Output Screenshot - Problem 8 (Test Case 3)*

**Test case 4 - Boundary (1 character)**

![Output Screenshot - Problem 8 (Test Case 4)](images/outputs/p08_tc4.png)

*Figure: Output Screenshot - Problem 8 (Test Case 4)*

### 10. Conclusion

The program compresses a string into character-run form by comparing neighbouring characters with a while loop and reports whether the result is shorter than the original. It demonstrates string indexing, concatenation and decision making. The outputs for repeated, single and non-repeating characters were all correct, so the objective was achieved.

---

## Problem 9 - Student Marks Matrix Analysis

*Activity case study 42*

### 1. Problem Statement

The marks of three students (Asha, Bala and Chitra) in three subjects (Python, Maths and Physics) are to be stored in a nested list (a matrix) where each row belongs to one student and each column to one subject. Write a Python program that reads the nine marks using nested loops.

The program must display the total marks of each student (row-wise total) and identify the topper (the first student with the highest total). It must then display the average marks of each subject (column-wise average) and flag every subject whose average is below 50 as a 'Low average' subject.

### 2. Objective

- To represent tabular data using a nested list and access elements with marks[i][j].
- To use nested loops for reading input and while loops for row-wise and column-wise processing.
- To find a maximum and to flag values below a threshold.

### 3. Assumptions

- Marks are integers between 0 and 100 for every student and subject.
- The matrix always has 3 rows (students) and 3 columns (subjects).
- If two students have the same highest total, the first one in the list is declared the topper.
- A subject is 'Low average' only if its average is strictly less than 50.

### 4. Flowchart

![Flowchart - Problem 9](images/flowcharts/p09_flowchart.png)

*Figure: Flowchart - Problem 9*

### 5. Algorithm

1. Start.
2. Create lists subjects, names and an empty list marks.
3. Using nested loops, read marks[i][j] for each student i and each subject j.
4. Set best_total = -1 and i = 0.
5. While i < 3: total = sum of marks[i] and display it.
6. If total > best_total, set best_total = total and topper = i.
7. Increase i by 1.
8. Display the topper's name and best_total; set j = 0.
9. While j < 3: col_total = sum of marks[0][j], marks[1][j], marks[2][j] and avg = col_total / 3; display avg.
10. If avg < 50, display "Low average".
11. Increase j by 1.
12. Stop.

### 6. Pseudocode

```text
BEGIN
    subjects <- ["Python", "Maths", "Physics"]
    names <- ["Asha", "Bala", "Chitra"]
    marks <- empty list
    FOR i FROM 0 TO 2 DO
        row <- empty list
        FOR j FROM 0 TO 2 DO
            READ mark ; ADD mark to row
        END FOR
        ADD row to marks
    END FOR
    best_total <- -1 ; i <- 0
    WHILE i < 3 DO
        total <- sum of all values in marks[i]
        DISPLAY names[i], total
        IF total > best_total THEN
            best_total <- total ; topper <- i
        END IF
        i <- i + 1
    END WHILE
    DISPLAY names[topper], best_total
    j <- 0
    WHILE j < 3 DO
        col_total <- marks[0][j] + marks[1][j] + marks[2][j]
        avg <- col_total / 3
        DISPLAY subjects[j], avg
        IF avg < 50 THEN DISPLAY "Low average"
        j <- j + 1
    END WHILE
END
```

### 7. Working Python Code

```python
# Problem 9: Student Marks Matrix Analysis
subjects = ["Python", "Maths", "Physics"]
names = ["Asha", "Bala", "Chitra"]
marks = []                                   # nested list: one row per student

# Read the 3 x 3 matrix using nested loops
for i in range(3):
    row = []
    for j in range(3):
        row.append(int(input(f"Marks of {names[i]} in {subjects[j]}: ")))
    marks.append(row)

# Row-wise totals and topper
best_total = -1
topper = 0
i = 0
print("--- Student totals ---")
while i < 3:
    total = 0
    for m in marks[i]:
        total = total + m
    print(f"{names[i]:<8}: {total}")
    if total > best_total:
        best_total = total
        topper = i
    i = i + 1
print(f"Topper  : {names[topper]} ({best_total})")

# Column-wise averages and low-average subjects
j = 0
print("--- Subject averages ---")
while j < 3:
    col_total = 0
    for k in range(3):
        col_total = col_total + marks[k][j]
    avg = col_total / 3
    print(f"{subjects[j]:<8}: {avg:.2f}")
    if avg < 50:
        print("         >> Low average")
    j = j + 1
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (no low subject) | Asha: 80 70 60<br>Bala: 40 45 50<br>Chitra: 90 85 95 | Chitra = 270<br>Topper = Chitra (270)<br>Maths = 66.67<br>'Low average' not displayed | Chitra : 270<br>Topper : Chitra (270)<br>Maths : 66.67<br>Not displayed | PASS |
| 2. Low-average subjects | Asha: 30 40 35<br>Bala: 45 40 55<br>Chitra: 50 60 20 | Topper = Bala (140)<br>Python = 41.67<br>Physics = 36.67<br>Low = Low average | Topper : Bala (140)<br>Python : 41.67<br>Physics : 36.67<br>>> Low average | PASS |
| 3. Boundary (all 50, tie) | All nine marks = 50 | Topper = Asha (150)<br>Python = 50.00<br>'Low average' not displayed | Topper : Asha (150)<br>Python : 50.00<br>Not displayed | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (no low subject)**

![Output Screenshot - Problem 9 (Test Case 1)](images/outputs/p09_tc1.png)

*Figure: Output Screenshot - Problem 9 (Test Case 1)*

**Test case 2 - Low-average subjects**

![Output Screenshot - Problem 9 (Test Case 2)](images/outputs/p09_tc2.png)

*Figure: Output Screenshot - Problem 9 (Test Case 2)*

**Test case 3 - Boundary (all 50, tie)**

![Output Screenshot - Problem 9 (Test Case 3)](images/outputs/p09_tc3.png)

*Figure: Output Screenshot - Problem 9 (Test Case 3)*

### 10. Conclusion

The program stores marks in a nested list, uses nested loops to read them, and applies row-wise and column-wise processing to find totals, the topper and low-average subjects. It demonstrates nested lists and loop control. Results for the normal, low-average and tie cases matched manual calculation.

---

## Problem 10 - Tuple-Based Product Catalogue Audit

*Activity case study 49*

### 1. Problem Statement

A store keeps its product catalogue as a list of tuples, where each tuple holds (product id, name, price, stock quantity). Write a Python program that audits this catalogue. The program reads a reorder level from the user.

For every product the program unpacks the tuple. A record is INVALID if the price is zero or negative or the stock is negative. For a valid record, the inventory value (price x stock) is calculated and added to the total, and the product is marked REORDER if its stock is below the reorder level, otherwise OK.

Display a formatted table of all products and finally display the total inventory value of the valid records.

### 2. Objective

- To store records as tuples inside a list and to use tuple unpacking.
- To iterate over a list of tuples with a for loop and validate each record.
- To calculate totals and flag items needing replenishment.

### 3. Assumptions

- The catalogue contains five records, defined inside the program as a list of tuples.
- The reorder level entered by the user is a non-negative integer.
- Invalid records are displayed but are excluded from the inventory value.
- A product needs replenishment only if its stock is strictly less than the reorder level.

### 4. Flowchart

![Flowchart - Problem 10](images/flowcharts/p10_flowchart.png)

*Figure: Flowchart - Problem 10*

### 5. Algorithm

1. Start.
2. Create the list catalogue of tuples (id, name, price, stock).
3. Read reorder_level.
4. Set total_value = 0 and display the table header.
5. For each product in catalogue, repeat steps 6 to 9.
6. Unpack the tuple into pid, name, price and stock.
7. If price <= 0 or stock < 0, display "INVALID RECORD" and continue with the next product.
8. Calculate value = price x stock and add it to total_value.
9. If stock < reorder_level, status = REORDER; otherwise status = OK. Display the product row.
10. After the last product, display total_value.
11. Stop.

### 6. Pseudocode

```text
BEGIN
    catalogue <- list of tuples (id, name, price, stock)
    READ reorder_level
    total_value <- 0
    DISPLAY table header
    FOR EACH product IN catalogue DO
        (pid, name, price, stock) <- product
        IF price <= 0 OR stock < 0 THEN
            DISPLAY pid, name, "INVALID RECORD"
        ELSE
            value <- price * stock
            total_value <- total_value + value
            IF stock < reorder_level THEN
                status <- "REORDER"
            ELSE
                status <- "OK"
            END IF
            DISPLAY pid, name, price, stock, value, status
        END IF
    END FOR
    DISPLAY total_value
END
```

### 7. Working Python Code

```python
# Problem 10: Tuple-Based Product Catalogue Audit
# Each record is a tuple: (product id, name, price, stock quantity)
catalogue = [
    ("P101", "Notebook", 45.0, 120),
    ("P102", "Pen", 10.0, 8),
    ("P103", "Stapler", -60.0, 15),     # invalid: negative price
    ("P104", "Marker", 30.0, -5),       # invalid: negative stock
    ("P105", "Folder", 25.0, 40),
]

reorder_level = int(input("Enter reorder level: "))
total_value = 0.0

print(f"{'ID':<6}{'Name':<10}{'Price':>8}{'Stock':>7}{'Value':>10}  Status")
for product in catalogue:
    pid, name, price, stock = product          # tuple unpacking
    if price <= 0 or stock < 0:
        print(f"{pid:<6}{name:<10}  INVALID RECORD")
    else:
        value = price * stock
        total_value = total_value + value
        if stock < reorder_level:
            status = "REORDER"
        else:
            status = "OK"
        print(f"{pid:<6}{name:<10}{price:>8.2f}{stock:>7}{value:>10.2f}  {status}")

print(f"Total inventory value : {total_value:.2f}")
```

### 8. Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|---|---|---|---|---|
| 1. Normal (level 10) | reorder level = 10 | P102 = REORDER<br>P103 = INVALID<br>Total inventory = 6480.00 | P102 Pen 10.00 8 80.00 REORDER<br>P103 Stapler INVALID RECORD<br>Total inventory value : 6480.00 | PASS |
| 2. High reorder level | reorder level = 50 | P101 = OK<br>P102 = REORDER<br>P105 = REORDER<br>Total inventory = 6480.00 | P101 Notebook 45.00 120 5400.00 OK<br>P102 Pen 10.00 8 80.00 REORDER<br>P105 Folder 25.00 40 1000.00 REORDER<br>Total inventory value : 6480.00 | PASS |
| 3. Special (level 0) | reorder level = 0 | P102 = OK<br>P105 = OK<br>'REORDER' not displayed | P102 Pen 10.00 8 80.00 OK<br>P105 Folder 25.00 40 1000.00 OK<br>Not displayed | PASS |
| 4. Boundary (stock = level) | reorder level = 8 | P102 = OK<br>P104 = INVALID | P102 Pen 10.00 8 80.00 OK<br>P104 Marker INVALID RECORD | PASS |

### 9. Output Screenshots

**Test case 1 - Normal (level 10)**

![Output Screenshot - Problem 10 (Test Case 1)](images/outputs/p10_tc1.png)

*Figure: Output Screenshot - Problem 10 (Test Case 1)*

**Test case 2 - High reorder level**

![Output Screenshot - Problem 10 (Test Case 2)](images/outputs/p10_tc2.png)

*Figure: Output Screenshot - Problem 10 (Test Case 2)*

**Test case 3 - Special (level 0)**

![Output Screenshot - Problem 10 (Test Case 3)](images/outputs/p10_tc3.png)

*Figure: Output Screenshot - Problem 10 (Test Case 3)*

**Test case 4 - Boundary (stock = level)**

![Output Screenshot - Problem 10 (Test Case 4)](images/outputs/p10_tc4.png)

*Figure: Output Screenshot - Problem 10 (Test Case 4)*

### 10. Conclusion

The program audits a catalogue stored as a list of tuples by unpacking each record, rejecting invalid records, calculating inventory value and flagging products that need reordering. It demonstrates tuples, tuple unpacking and a for loop over a sequence of records. All four test cases gave the expected status and total value.
