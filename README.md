# Predicting Next Hour Waste Heat Availability in a Data Center: A Case Study of the Frontier Supercomputer

**Nkezi Emmanuel Akofor** · Student ID 202674785 · nna56@mail.aub.edu
Department of Civil and Environmental Engineering, American University of Beirut
MECH 658: Introduction to Machine Learning

📄 **Final report:** [Nkezi Akofor Final Report, MECH 658 (PDF)](Nkezi%20Akofor%20Final%20Report%2C%20MECH%20658.pdf)

## About this project

This is my final project for MECH 658. I wanted to know whether the waste heat of a large supercomputer can be forecast one hour ahead, because a heat pump that reuses this heat has to be scheduled before the heat arrives. I used one year (2023) of public 10-minute facility data from the Frontier supercomputer at Oak Ridge National Laboratory.

I asked three questions:

1. Do computing power, coolant temperatures and coolant flow improve the forecast beyond past waste heat alone?
2. Does the way a model is trained over the year decide whether it beats a simple "same as last hour" forecast (persistence)?
3. How far ahead does the forecast stay useful, and where does it fail?

To answer them I compared persistence, linear and ridge regression, gradient boosting, a recurrent neural network (RNN) and a long short-term memory network (LSTM), always testing on hours the models had never seen.

## What I found

- **The facility measurements did not help.** Adding computing power, temperatures and flow to past heat changed the validation error by at most 0.02 MW, because these signals move at the same time as the heat.
- **Retraining was the key.** Models trained once on January–August were 13–43% worse than persistence in November–December, after the cooling system changed to a calmer mode. When I retrained the models every month on the last 90 days, the RNN became 14.4% more accurate than persistence over February–December (95% CI 12.6–16.1%).
- **The forecast is most useful for the next few hours.** Most of the remaining error comes from sudden jumps when large computing jobs start or stop, which the data cannot predict.

## Files

| File | Description |
|---|---|
| [`Nkezi Akofor Final Report, MECH 658.pdf`](Nkezi%20Akofor%20Final%20Report%2C%20MECH%20658.pdf) | My final project report. |
| `notebook.ipynb` | My complete notebook: data cleaning, all models, ablations, figures and tables. It is saved with its outputs, so every figure and table can be viewed directly on GitHub. |
| `Frontier HPC & Facility Data.xlsx` | The 2023 Frontier facility dataset I used. |

## How to run my notebook

1. Install Python 3.11 or newer.
2. Install the libraries: `pip install numpy pandas matplotlib openpyxl scikit-learn torch jupyter`
3. Keep `Frontier HPC & Facility Data.xlsx` in the same folder as `notebook.ipynb`.
4. Open the notebook in Jupyter or VS Code and run all cells from top to bottom. It saves its figures to a `figures_rnn_lstm/` folder and its tables to a `results_rnn_lstm/` folder, which it creates itself.

## Data source

The dataset was released by Oak Ridge National Laboratory under the CC BY 4.0 licence:

- J. Sun, Z. Gao, D. Grant, K. Nawaz, P. Wang, C.-M. Yang, P. Boudreaux, S. Kowalski and S. Huff (2024). Energy dataset of Frontier supercomputer for waste heat recovery. *Scientific Data*, 11, 1077. https://www.nature.com/articles/s41597-024-03913-w
- J. Sun (2024). Frontier HPC & Facility Data [dataset], figshare, version 4. https://figshare.com/articles/dataset/Dataset_of_Frontier_supercomputer/24391240/4
