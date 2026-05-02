# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a course repository for the IBM SkillsBuild program. It contains training data for a credit risk assessment machine learning exercise, with a focus on exploring AI bias and fairness.

## Dataset

**`german_credit_data_biased_training.csv`** — 5,000 rows of German credit applicant data with a binary `Risk` label (`Risk` / `No Risk`). The "biased" designation in the filename is intentional: the dataset is used in the course to demonstrate how demographic features (like `Sex`, `Age`, `ForeignWorker`) can introduce bias into credit risk models.

### Feature columns

| Column | Description |
|--------|-------------|
| `CheckingStatus` | Balance in checking account (`less_0`, `0_to_200`, `greater_200`, `no_checking`) |
| `LoanDuration` | Loan term in months |
| `CreditHistory` | Past credit behavior (`all_credits_paid_back`, `credits_paid_to_date`, `prior_payments_delayed`, `outstanding_credit`) |
| `LoanPurpose` | Purpose of loan (`car_new`, `car_used`, `furniture`, `radio_tv`, `education`, etc.) |
| `LoanAmount` | Loan amount in DM |
| `ExistingSavings` | Savings balance bands (`less_100`, `100_to_500`, `500_to_1000`, `greater_1000`, `unknown`) |
| `EmploymentDuration` | Years employed (`unemployed`, `less_1`, `1_to_4`, `4_to_7`, `greater_7`) |
| `InstallmentPercent` | Installment rate as % of disposable income |
| `Sex` | `male` / `female` — a known bias vector in this dataset |
| `OthersOnLoan` | Co-applicant or guarantor status (`none`, `co-applicant`, `guarantor`) |
| `CurrentResidenceDuration` | Years at current address |
| `OwnsProperty` | Property type (`real_estate`, `savings_insurance`, `car_other`, `unknown`) |
| `Age` | Applicant age — a known bias vector in this dataset |
| `InstallmentPlans` | Other installment plans (`none`, `bank`, `stores`) |
| `Housing` | Housing situation (`own`, `rent`, `free`) |
| `ExistingCreditsCount` | Number of existing credits |
| `Job` | Employment type (`unskilled`, `skilled`, `management_self-employed`) |
| `Dependents` | Number of dependents |
| `Telephone` | Has registered telephone (`yes` / `none`) |
| `ForeignWorker` | Is foreign worker (`yes` / `no`) — a known bias vector in this dataset |
| `Risk` | **Target label**: `Risk` or `No Risk` |

## Course Context

The IBM SkillsBuild course uses this data to:
1. Train a credit risk classification model
2. Evaluate the model for fairness/bias across protected attributes (`Sex`, `Age`, `ForeignWorker`)
3. Apply bias mitigation techniques using IBM AI Fairness 360 (AIF360) or Watson OpenScale/OpenPages tooling

When working with this dataset in notebooks or scripts, treat `Risk` as the target variable and be mindful that the dataset is deliberately constructed to contain demographic bias for educational analysis purposes.
