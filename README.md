# EMI Calculator

A simple EMI (Equated Monthly Instalment) calculator built with plain HTML, CSS and JavaScript.

**Live demo:** https://jagadeesh0709.github.io/emi-calculator/

## Features

- Enter loan amount, annual interest rate and tenure (in years or months)
- Shows monthly EMI, total interest and total amount payable
- Bar showing principal vs interest share
- Results update as you type
- Input validation with clear error messages
- Handles 0% interest (where the standard formula would divide by zero)
- Works on mobile and desktop

## Formula

EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)

- P = loan amount
- r = monthly interest rate = annual rate ÷ 12 ÷ 100
- n = tenure in months

Example: ₹5,00,000 at 10% for 5 years gives an EMI of about ₹10,624.

## How to run

Open `index.html` in any browser. No installation needed.

## Possible improvements

- Month-by-month repayment schedule
- Sliders for quick adjustments
- Download the schedule as a PDF or CSV
