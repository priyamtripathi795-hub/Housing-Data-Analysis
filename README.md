# Loan Default Analysis Dashboard (Power BI)

A three-page Power BI report analyzing loan applicants, default patterns, applicant demographics and financial risk from 2013 to 2018.

## Objective
Identify applicant groups with higher default rates and track yearly changes in loan amount and defaults.

## Dataset
- Approximately 255,000 loan records from 2013–2018.
- Fields used include loan amount, loan date, purpose, employment type, income, credit score, age, marital status, education, dependents and default status.
- Dataset source: _Add the dataset name and link here._

## Tools
- Power BI Desktop
- Power Query
- DAX

## Dashboard pages

### 1. Loan Default & Overview
Shows loan amount by purpose, average income and default rate by employment type, average loan by age group, and yearly default rate.

![Loan Default & Overview](images/page1.jpg)

### 2. Applicant Demographics & Financial Profile
Explores median loan amount by credit score category, loan amount by age group and marital status, dependent status, and education type.

![Applicant Demographics & Financial Profile](images/page2.jpg)

### 3. Financial Risk Matrix
Shows year-over-year changes in loan amount and default loans, alongside loan amount by credit score band and marital status, income bracket and employment type.

![Financial Risk Matrix](images/page3.jpg)

## Key insights
- **Employment type:** Default rate is highest for unemployed applicants (13.6%), followed by part-time (12.0%), self-employed (11.5%) and full-time (9.5%).
- **Yearly default rate:** It remained relatively stable, between approximately 11.5% and 11.7%.
- **Income:** High-income applicants account for about 67% of the total loan amount of 32.58 billion (medium 22%, low 11%).
- **Loan purpose:** Total loan amounts are similar across purposes, approximately 6.50 to 6.55 billion each.
- **Year-over-year change:** Loan amount changed between -1.5% and +1.7%, while default loan count changed between -2.8% and +2.7%.

## Recommendations
- Apply closer income and repayment checks to unemployed and part-time applicants.
- Monitor default rates by employment type regularly.

## DAX measures
The report uses dedicated measure tables to keep calculations organized. Three examples are shown below.

### Default Rate by Employment type
```DAX
Default Rate by Employment type =
VAR TotalRecords = COUNTROWS('Query1')
VAR DefaultCases =
    COUNTROWS(FILTER('Query1', 'Query1'[Default] = TRUE()))
RETURN
    DIVIDE(DefaultCases, TotalRecords) * 100
```

### YOY Loan Amount change
```DAX
YOY Loan Amount change =
VAR ThisYear = MAX(Query1[Year])
VAR CurrentYear =
    CALCULATE(SUM(Query1[LoanAmount]), Query1[Year] = ThisYear)
VAR PreviousYear =
    CALCULATE(SUM(Query1[LoanAmount]), Query1[Year] = ThisYear - 1)
RETURN
    IF(
        ISBLANK(PreviousYear),
        BLANK(),
        DIVIDE(CurrentYear - PreviousYear, PreviousYear) * 100
    )
```

### YOY Default Loans change
```DAX
YOY Default Loans change =
VAR ThisYear = MAX(Query1[Year])
VAR CurrentYear =
    CALCULATE(COUNTROWS(Query1), Query1[Default] = TRUE(), Query1[Year] = ThisYear)
VAR PreviousYear =
    CALCULATE(COUNTROWS(Query1), Query1[Default] = TRUE(), Query1[Year] = ThisYear - 1)
RETURN
    IF(
        ISBLANK(PreviousYear),
        BLANK(),
        DIVIDE(CurrentYear - PreviousYear, PreviousYear) * 100
    )
```

2013 is the base year, so it has no year-over-year value.

## How to open
Download `Loan_Default_Analysis.pbix` and open it in Power BI Desktop.

## Author
Priyam Tripathi
