# Deal or No Deal: when should a contestant take the banker's offer?

A contestant should judge the banker's offer as a share of the mean of the unopened cases, not by its size in dollars. This notebook solves the game as an optimal stopping problem and reaches three results:

- **A contestant who maximizes expected winnings deals only above a threshold of 100% to 107% of that mean.** The rule is exact. It raises expected winnings from 131,478 USD to 141,068 USD, and 200,000 simulated games confirm it.
- **A rule built on dollar thresholds loses to refusing every offer.** It ignores which cases are still closed, so it sells the best positions too cheaply.
- **A risk-averse contestant deals sooner, at a threshold that depends on the cases left.** An exact recursion over the remaining cases gives the smallest offer worth taking.

![Line chart of the banker's offer as a share of the mean of the unopened cases, by round. The typical offer rises from 17% in round 1 to 96% in round 9. The deal threshold stays near 107% and falls to 100% in round 9, so offers reach it only in the last three rounds.](figures/deal_threshold.png)

**Read the analysis:** [deal_or_no_deal.ipynb](deal_or_no_deal.ipynb). GitHub shows it with every table and figure, so nothing needs to be installed to read it.

## Run it

```
conda env create -f environment.yml
conda activate deal-or-no-deal-analysis
jupyter lab deal_or_no_deal.ipynb
```

The notebook runs from top to bottom in about a minute. It was last run with Python 3.13, NumPy 2.4, SciPy 1.17, pandas 2.3 and Matplotlib 3.10.

## Files

| File | Contents |
|---|---|
| `deal_or_no_deal.ipynb` | The analysis: model, exact solution, simulation and checks |
| `data/prize_amounts.csv` | The 26 amounts in the cases |
| `data/banker_offer_model.csv` | The banker's offer as a percentage of the mean of the unopened cases, by round |
| `figures/deal_threshold.png` | The figure above, written by the notebook |
| `environment.yml` | The conda environment |

## Source

The banker's offers come from Table 1 (television version) of Ritcey, D. and Ranjan, P. (2010), [Statistical models for the banker's offer in Deal or No Deal](http://www.acadiau.ca/~pranjan/research/Ritcey_Ranjan.pdf), *Atlantic Electronic Journal of Mathematics*, 4(1), 1–22.
