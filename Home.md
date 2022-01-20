Welcome to the ML_AccountingFraud wiki!

# Abstract
In this paper, we examine the effectiveness of using machine learning (ML) techniques to develop fraud prediction models. We identify methodological issues in the recent papers which use ML methods to predict accounting irregularities; notably, we investigate the role of multicollinearity in the variables used as predictors by prior research. We then examine eight ML techniques to predict fraud. We find that a set of ML methods that are new to the accounting literature substantially outperform the effectiveness of the model used by prior studies. The results show that an adaptive boosting approach combined with logistic regression has the highest sensitivity and can detect AAERs up to 4 years earlier than SEC does.

N.B: A preprint will be released in early February. If you are interested to have a preview, please email me.

# What?
This project aims to create an early warning system by using financial ratios from annual statements for detecting misstatements leading to an [SEC AAER](https://www.sec.gov/divisions/enforce/friactions.htm). 

# How?
We first evaluate two alternative choices of predictors for multicollinearity. We then train eight machine learning models (SVM with a financial kernel as in [Cecchini et al 2010](https://pubsonline.informs.org/doi/abs/10.1287/mnsc.1100.1174), RUSBoost as in [Bao et al 2020](https://onlinelibrary.wiley.com/doi/abs/10.1111/1475-679X.12292), SVM, Logistic Regression as in [Dechow et al 2011](https://doi.org/10.1111/j.1911-3846.2010.01041.x), AdaBoost with Logistic Regression, Artificial Neural Network, and a weighted average of all previous techniques named fused ML). 

# Results:
We find that using raw quantitative figures from financial statements leads to high multicollinearity. The AdaBoost with LR as the base model has the highest sensitivity at the top 1 percentile. The same model is able to predict AAERS up to 4 years ahead of SEC. 