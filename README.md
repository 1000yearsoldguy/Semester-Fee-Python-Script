# Semester Fee Python Script

A small command-line calculator for UIU trimester fees. It splits the semester fee into installments based on percentages you provide, and accounts for the trimester registration fee.

## Requirements

- Python 3.6+ (uses f-strings)
- No third-party dependencies

## Usage

```bash
python "Semester Fee Python Script.py"
```

The script asks for:

1. **Credits** taken this trimester (each credit is BDT 5000).
2. **Number of installments**.
3. **Installment percentages**, space-separated, which must sum to 100 (e.g. `40 30 30`).
4. **Whether UIU is taking the registration fee** (`Yes`/`No`).
   - `No`: the BDT 5000 registration fee is added to the first installment.
   - `Yes`: you enter the registration fee amount, it is subtracted from the total, and installments are calculated on the remaining amount.

## Fee Rules

| Item | Value |
| --- | --- |
| Per-credit fee | BDT 5000 |
| Trimester registration fee | BDT 5000 |

```text
Total fee = credits * 5000
Installment i = (percentage_i / 100) * total fee
```

When UIU collects the registration fee separately, installments are computed on `total fee - registration fee`.

## Example

```text
In UIU, each credit is BDT 5000 and the trimester registration fee is BDT 5000
-----------------------------------------------------------------------------
How many credits have you taken in this trimester? : 12
How many installments are there in this trimester? : 3
Mention installment percentages (separated by spaces): 40 30 30
Is UIU taking the registration fee? (Yes/No): no
-----------------------------------------------------------------------------
Installment Number 1: 40% of total fee = 24000.00 + 5000.00 = 29000.00
Installment Number 2: 30% of total fee = 18000.00
Installment Number 3: 30% of total fee = 18000.00
```

## Notes

- Fees are hardcoded in `Semester Fee Python Script.py`; edit `credit_value` and `trimester_registration_fee` there if rates change.
- Input values are not validated beyond the percentage sum check; invalid input will raise a `ValueError`.
