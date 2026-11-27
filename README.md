# Market Basket Analysis for Retail Upselling

HCLTech Career Shaper Programme | III Year Industry Project | Project No. 42

## Overview
Association rule mining (Apriori, FP-Growth) on retail transaction data to find
products that are frequently bought together, and to suggest transparent,
testable merchandising ideas (optional bundles, shelf placement).

## Data Disclosure
The dataset has 500 supplied rows and 4,500 clearly disclosed **synthetic** rows
(generated with seeded product affinities). Findings are illustrative only and
must be revalidated on real transaction data. No personally identifiable
information is included.

## Project Structure
```
├── data/            dataset.csv, data_dictionary.csv
├── notebooks/       EDA notebook (.ipynb)
├── outputs/         association_rules.csv
├── docs/            synopsis, report, EDA PDF
└── requirements.txt
```

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/EDA_Notebook.ipynb
```

## Key Results
- 5,000 rows, 6 columns, 2,000 transaction IDs, 12 products
- 1,500 multi-item baskets
- 24 directional rules (support >= 2%, confidence >= 30%, lift >= 1.2)
- Strongest illustrative rules: Chips <-> Dip, Cola <-> Dip, Chips <-> Cola, Shampoo <-> Conditioner

## Limitations
Synthetic records, seeded affinities, inconsistent original prices, no
timestamp/store identifiers, and association rules are not causal.

## Author
Himank Goswami, ABES Engineering College, Ghaziabad
