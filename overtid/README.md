# Overtid på fri

A small web app that calculates pay for days off worked, and compares overtime pay with the day rate. It replaces a spreadsheet and works well on phones and on desktop.

**Open the app:**  [Overtid](https://johnnyaadland-cpu.github.io/Nordvant-Apps/overtid/index.html)

## What it does

- Calculates **overtime 50 %** and **overtime 100 %** for a chosen number of days.
- Calculates the **day rate** (3/30 of monthly salary per day).
- Shows the **difference** between the day rate and overtime 50 %.
- Compares 1, 3, 7, 14 and 21 days in one table.
- Shows the day rate per day.

## How to use

1. Enter the values from your agreement: overtime 50 % rate (kr/h), overtime 100 % rate (kr/h), monthly salary and hours per day.
2. Pick the number of days with the **−** and **+** buttons or type it in.
3. Read the results straight away. Everything updates as you type.

## Formulas

| Result | Calculation |
| --- | --- |
| Overtime 50 % | rate 50 % × hours per day × days |
| Overtime 100 % | rate 100 % × hours per day × days |
| Day rate | monthly salary × 3/30 × days |
| Difference | day rate − overtime 50 % |

## Good to know

- The layout adapts to the screen: single column on phones, two columns on desktop.
- The app is in Norwegian, with an EN button for English.
- The numbers you enter are saved in your own browser only. Nothing is sent to a server.
- It is a single file (`index.html`) with no dependencies, so it works without any setup.
- The app is a calculation aid. Check results against your agreement and payslip.
