# Problem-Set-4-Econ_3916_PS4

The Model That Fit Too Well

ECON 3916 Applied Data Analytics, Problem Set 4

Overview

This project tests whether a high R-squared means a revenue forecast can be trusted. It uses a simulated panel of 400 stores (seed 42) with a known revenue equation, including irrelevant and collinear predictors.

Key findings

1. The linear model looks strong on R-squared

R-squared is 0.895 on all stores, 0.885 on 280 training stores and 0.909 on 120 held-out stores. Adding three pure-noise columns still raised it from 0.8950 to 0.8959.

2. Diagnostics show problems it hides

Residuals curve with floor area and spread out as stores get larger. The robust (HC3) standard error for floor area is 0.010, against a classical 0.003.
The smallest fifth of stores is over-forecast by 48.6 on average, while the third and fourth fifths are under-forecast by 20.9 and 30.4.
Collinearity is severe (VIF 136.9 for traffic_income), but removing that variable barely changes R-squared (0.8950 to 0.8948).

3. The chosen model depends on how it is validated

Method	Predictors chosen
Single train/held-out split	13
Five-fold cross-validation	10

The cross-validated MSE is 563.6, with a rough interval of -163.7 to 1,290.9. MSE cannot be negative, so the interval is unreliable. The same data chose and scored the model, so 563.6 is likely optimistic.

Recommendations
Do not judge the model on R-squared alone.
Model the curve in floor area and report robust standard errors.
Confirm performance on new stores before relying on the forecast.
