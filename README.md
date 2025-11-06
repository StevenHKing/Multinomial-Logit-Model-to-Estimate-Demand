# Demand Estimation with the Multinomial Logit (MNL) Model

This project demonstrates **econometric demand estimation** using the Multinomial Logit (MNL) model — one of the most widely used models in marketing and economics.  
The analysis estimates customer choice probabilities among competing smartphone products, predicts market shares, and evaluates model fit.

---

## Project Highlights
- **Tools:** R, tidyverse, mlogit  
- **Concepts:** Discrete choice modeling, price sensitivity, utility theory, endogeneity  
- **Dataset:** Smartphone choice and attribute data (6 products, 3 years of customers)  
- **Approach:**  
  1. Restructure data into a *choice set* (n×6 rows)  
  2. Fit nested MNL models of increasing complexity  
  3. Compare model fit using Hit Rate and McFadden’s Pseudo-R²  
  4. Interpret parameters as brand preference, price elasticity, and product appeal  

---

## Key Takeaways
- The MNL model successfully predicted **brand-level market shares** with high accuracy.  
- Adding **price** and **product-specific effects** improved model fit from 0.002 → 0.042 (Pseudo-R²).  
- Negative price coefficients confirm **rational demand behavior** — higher prices reduce choice probability.  
- Endogeneity discussion connects classroom econometrics to real-world pricing strategy.  

---

## Example Output
| Model | Variables | Brand Hit Rate | Product Hit Rate | Pseudo-R² |
|:------|:-----------|:---------------|:-----------------|:----------|
| Brand-only | Apple, Samsung | 35.5% | 24.0% | 0.002 |
| +Price | Apple, Samsung, Price | 35.6% | 24.8% | 0.037 |
| +Product Dummies | phone_id, Price | **36.7%** | **26.9%** | **0.042** |

---

## Career / MBA Relevance
This project illustrates practical understanding of:
- **Consumer choice modeling** and **market response to price**
- Linking **micro-level behavior** to **aggregate demand**
- Quantitative methods used in marketing analytics, pricing, and consulting

> “I built and interpreted a Multinomial Logit demand model in R to estimate smartphone market shares, quantify price sensitivity, and evaluate model performance using real customer data.”

![Predicted vs Actual Market Shares](market_share_plot.png)

R, Econometrics, Marketing-Analytics, Discrete-Choice, Data-Science, MBA

---
*Author: Steven H. King — UC San Diego, MGT 100 Project (2025)*
