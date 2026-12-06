# cds3004-steam-top1000-mining
Group Project: What Separates High-Attention Games in Steam's Top 1000?


- **Team Members:**
  - Zhou Yuting (`4076071`)
  - Lam Ting Hang (`4286494`)
- **GitHub Repository (Public):** `[https://github.com/zhouzzz-zzz/cds3004-steam-top1000-mining.git]`

## Project Overview

This project investigates which observable store-page positioning features (price, discount, primary genre, and community tags) are associated with higher player attention (`HighAttention`, measured by review count at or above the 66.7th percentile within each release year) among paid titles in Steam's Top 1000 (March 2026 snapshot from Kaggle).

- **Raw Snapshot:** 1,000 Steam titles
- **Final Analysis Cohort:** 377 paid games released in 2024–2026 (by 31 March 2026) with valid review counts (`126` HighAttention / `251` LowerAttention; baseline rate `33.4%`)
- **Methods Used:** Data auditing & cleaning, exploratory analysis (price bands & top 10 tags), K-Means clustering ($k = 4$), classification (Decision Tree vs. KNN with 5-fold cross-validation and held-out test evaluation), Apriori association rule mining (with threshold sensitivity analysis across `0.03`, `0.05`, and `0.08`), and concept-screening application across three hypothetical cases.

## Submission Package Contents

- `README.md`: Project summary, public GitHub repository link, directory guide, and Agent trajectory references.
- `<downloaded_github_repo_folder>/`: Project code, data (`data/raw`, `data/processed`), and output tables/figures (`outputs/tables`, `outputs/figures`) downloaded from the public GitHub repository.
- `Report_CDS 3004.pdf`: Final group report in PDF format, including team member contributions.

## Agent-Use Trajectories
https://share.gemini.google/9UyhzbJLQFRp

## Team Contributions

- **Zhou Yuting (`4076071`):** PPT; data acquisition and cleaning; target definition; feature selection; classification design with cross-validation and threshold setting; association rule mining with sensitivity analysis; all figures and tables.
- **Lam Ting Hang (`4286494`):** Clustering diagnostics and cluster profiles; exploratory analysis of price bands and tags; three concept cases.
