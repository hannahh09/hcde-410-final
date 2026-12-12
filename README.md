# hcde-410-final

Final project for HCDE 410 (Human Centered Design & Engineering, University of Washington, 2026): a study of whether comments in the r/CovidVaccine Reddit forum take the same side on vaccines as the post they answer, and whether this differs for quick versus later comments. Data: Brambilla & Kharmale (2022), Harvard Dataverse, https://doi.org/10.7910/DVN/XJTBQM.
 
## Summary
 
**Research questions**
- **RQ1:** How often is a direct comment on the same side (pro- or anti-vaccine) as the post it replies to, compared with what chance alone would produce?
- **RQ2 (exploratory):** Is this rate different for comments posted within 6 hours of the post than for comments posted later?
 
**Method.** Each post was paired with the comments that reply directly to it, using only pairs where both the post and the comment have a Favor (pro-vaccine) or Against (anti-vaccine) stance label. This gave 660 pairs from 348 posts. The share of pairs on the same side was compared with the share expected by chance, and a shuffle (permutation) test with 10,000 shuffles checked whether the difference could be due to chance.
 
**Main findings**
- 68.0% of comments were on the same side as their post, compared with 62.1% expected by chance (higher than all 10,000 shuffles).
- Under Against posts, 39.0% of comments were Against (26.7% expected by chance), but 61.0% were Favor.
- Quick and later comments did not clearly differ (null result).
 
The stance labels were mostly assigned by a computer model, so the results describe patterns in labels within this one forum, not what people believed. Refer to Section 6 of the notebook for limitations.
 
## Repository contents
 
| File | Purpose |
|---|---|
| `A4.ipynb` | Full report (A4 proposal, A5 plan, A7 final report) with all analysis code |
| `figures/` | Figures 1 to 3, saved by the notebook when it runs |
| `LICENSE` | MIT License for the code and report in this repository |
| `.gitignore` | Keeps the dataset out of this repository |
| `README.md` | This file |
 
## Data
 
**Source.** Brambilla, M., & Kharmale, K. (2022). *COVID-19 Vaccine Discussions on Reddit with Sentiment, Stance, Topics, and Timing* [Data set]. Harvard Dataverse. https://doi.org/10.7910/DVN/XJTBQM
 
**License and terms of use.** The dataset's custom terms of use on Harvard Dataverse specify a Creative Commons Attribution 4.0 license (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/), which allows reuse with credit. Harvard Dataverse's Community Norms also ask users to cite the dataset and not to use the data to identify the people in it.
 
**Why the data is not in this repository.** Although CC BY 4.0 would allow redistribution, the files contain Reddit usernames and the full text of people's health opinions, and the people who wrote them did not agree to be studied. To reduce the risk of identifying anyone, this repository shares only code and aggregate results. The notebook never loads message text or usernames, and `.gitignore` keeps the `data/` folder out of GitHub.
 
## How to run
 
1. Clone this repository.
2. Download the dataset from https://doi.org/10.7910/DVN/XJTBQM (Access Dataset, then download all files) and unzip it.
3. In the repository folder, create a folder named `data`. Copy `summary-dataset/SummaryResults_Covid_All.csv` from the download into it, so the path is `data/SummaryResults_Covid_All.csv`.
4. Install the required Python packages: `pip install pandas numpy matplotlib jupyter`
5. Open `A4.ipynb` in Jupyter and select **Kernel > Restart & Run All**.
 
The shuffle tests use a fixed random seed (410), so the results match the report on every run. Figures are saved to `figures/`.
 
## License
 
The code and report in this repository are released under the MIT License (see `LICENSE`). The dataset is not covered by this license; it is shared by its authors under CC BY 4.0.