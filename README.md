# dce_trust
Statistical code for the analysis presented in the paper '''Confidence without acceptance for artificial intelligence in predictive medical testing'''.


The dataset from the previous paper '''Rafaï, I., Davin-Casalena, B., Dubois, D., Blayac, T., & Ventelou, B. (2025). Public hesitancy for AI-based detection of neurodegenerative diseases in France. Scientific Reports, 15(1), 26849. https://doi.org/10.1038/s41598-025-11917-8'''

## Variables in `data/DCE_data.csv`

| Variable | Type / values | Description | Analysis use |
|---|---|---|---|
| `ID` | Integer; randomly assigned | Study-specific respondent identifier, repeated across that respondent's alternatives. The preparation script assigns random integers using `set.seed(20261211)`; the original identifier is not included in `DCE_data.csv`. | Links choices to respondent-level characteristics and defines unique respondents. |
| `STR` | Integer identifier | Choice-set identifier; uniquely identifies one pair of alternatives. | Strata in the conditional logit models. |
| `ALT` | Integer, 0 or 1 | Alternative indicator from the survey data. | Alternative-specific constant (`a0`). |
| `choice` | Integer, 0 or 1 | 1 if this alternative was selected, 0 otherwise. | Outcome in the conditional logit models. |
| `Lecture` | Integer, 0 to 3 | Who interprets or communicates the test result: 0 = respondent/self, 1 = doctor, 2 = National Health Insurance (NHI), 3 = company. | Included as communicator controls (`c0`, `c2`, `c3`); self is the omitted category. |
| `Sensitivity` | Numeric proportion | Announced sensitivity (true-positive rate), with design levels 0.60, 0.70, and 0.95. | Used to construct the expected benefit and its AI interaction. |
| `Specificity` | Numeric proportion | Announced specificity (true-negative rate), with design levels 0.60, 0.70, and 0.95. | Used to construct the false-positive rate and its AI interaction. |
| `Price` | Numeric, euros | Announced out-of-pocket price of the test. | Price coefficient and monetary valuation of test attributes. |
| `AI` | Integer, 0 or 1 | 1 for an AI test using medical/health data only; otherwise 0. | Defines AI-based tests. |
| `AIplus` | Integer, 0 or 1 | 1 for an AI test using health data plus commercial, lifestyle, or consumption data; otherwise 0. | Identifies the additional cost associated with AI+. |
| `age` | Integer, years | Respondent age. | Subgroup analysis: below 55 versus 55 or older. |
| `CRT` | Integer score | Cognitive Reflection Test score (0 to 3). | Subgroup analysis: low score (<2) versus high score (>=2). |
| `Risk_r` | Integer, euros | Amount invested in the lottery with a known probability; design values are 0, 2, ..., 20. | Lottery grouping, known-risk subgroup analysis. |
| `Amb` | Integer, euros | Amount invested in the lottery with an unknown probability; design values are 0, 2, ..., 20. | Compared with `Risk_r` to classify lottery behavior. |
| `patience_r` | Numeric score | Amount invested in the later date in the temporal investment game (second decision). | Subgroup analysis: 30 or below (least patient) versus above 30 (most patient). |


## Variables constructed in the R Markdown analysis

| Derived variable | Definition | Interpretation |
|---|---|---|
| `AI_all` | `AI + AIplus` | Indicator for either AI technology. |
| `a0` | `ALT` | Alternative-specific constant. |
| `a1` | `Sensitivity * p` | Prevalence-weighted announced sensitivity. |
| `a2` | `(1 - Specificity) * (1 - p)` | Population-weighted false-positive rate. |
| `a3` | `AI_all` | AI technology indicator in the utility specification. |
| `a4` | `AIplus` | Additional indicator for commercial/lifestyle/consumption data. |
| `a5` | `Price` | Price attribute. |
| `a6` | `a1 * AI_all` | AI interaction with prevalence-weighted sensitivity. |
| `a7` | `a2 * AI_all` | AI interaction with the population-weighted false-positive rate. |
| `c0` | `Lecture == 0` | Self interprets/communicates result. |
| `c2` | `Lecture == 2` | NHI interprets/communicates result. |
| `c3` | `Lecture == 3` | Company interprets/communicates result. |
