# BRFSS-State-Level-Health-Forecasting-2011-2030-
**Overview**

This project forecasts state-level prevalence of diagnosed depression and fair or poor self-rated health through 2030 using data from the Behavioral Risk Factor Surveillance System (BRFSS). Multiple statistical and sub-epidemic forecasting approaches were evaluated and compared using retrospective performance metrics. The final forecasts were generated using state-specific ensemble models based on weighted interval score (WIS) performance.
The study evaluates forecasts for 45 U.S. states and compares:

ARIMA, Generalized Linear Models (GLM), Generalized Additive Models (GAM), Prophet, SubEpiPredict Rank 1, SubEpiPredict Rank 2, and Performance against a last-observation benchmark.

Forecasts were produced for annual prevalence estimates from 2025 through 2030.

# Data Source

Data were obtained from the Centers for Disease Control and Prevention (CDC) Behavioral Risk Factor Surveillance System (BRFSS) Prevalence Data (2011-Present). The dataset includes annual state-level prevalence estimates for health behaviors and outcomes among adults aged 18 years and older.

**Study Period**
Historical data: 2011-2024
Forecast horizon: 2025-2030

# Software

**Statistical Forecasting**
- StatModPredict (R Shiny)

**Sub-Epidemic Forecasting**
- SubEpiPredict Toolbox

**Analysis Environment**
- MATLAB R2025b
- Validation period: 2022-2024

# Reproducibility

**Step 1: Download the CDC BRFSS Prevalence Data dataset**
- (dataset identifier: (https://data.cdc.gov/Behavioral-Risk-Factors/Behavioral-Risk-Factor-Surveillance-System-BRFSS-P/dttw-5yxu))
  
**Step 2: Apply study inclusion criteria using *Filters***
- Break_Out = Overall
- Break_Out_Category = Overall
- Data_value_type = Crude Prevalence
- Data_value_unit = %
- *Additional outcome-specific filters are described in the manuscript.*

**Step 3: Generate Statistical Forecasts**

For every state and outcome:
- Train models using 2011–2021 data.
- Forecast 2022–2024.

Export:
- Point forecasts
- Prediction intervals
- Retrospective metrics

Refit using 2011–2024 data.

Generate forecasts through 2030.

**Step 4: Generate Sub-Epidemic Forecasts**

For each state and outcome:
- Maximum 2 sub-epidemics
- 20 optimization starts
- 40 bootstrap simulations

Export:
- Rank 1 forecasts
- Rank 2 forecasts
- Prediction intervals

**Step 5: Calculate Retrospective Metrics**

Evaluate forecasts against observed 2022–2024 values using:
- MAE
- MSE
- WIS
- Coverage
- Interval width

*WIS serves as the primary model-selection criterion.*

**Step 6: Construct Ensembles**

For each state-outcome combination:
- Rank all six candidate models.
- Select the two lowest-WIS models.
- Calculate inverse-WIS weights.
- Generate final ensemble forecasts for 2025–2030

**Step 7: Perform Sensitivity Analyses**

Replicate:

Ensemble Sensitivity
- Top-2 ensemble
- Top-3 ensemble
- Unweighted six-model ensemble

Forecast Plausibility Checks
- Identification of unstable Rank 2 forecasts
- Re-estimation excluding unstable models

# References

[1] Bleichrodt, A., Phan, A., Luo, R., Kirpich, A., & Chowell, G. (2025). StatModPredict: A user-friendly R-Shiny interface for fitting and forecasting with statistical models. PLOS ONE, 20(8), e0329791. https://doi.org/10.1371/journal.pone.0329791

[2] Centers for Disease Control and Prevention. (2026, September 15). Behavioral Risk Factor Surveillance System (BRFSS) prevalence data (2011 to present) [Data set]. Retrieved September 26, 2026, from https://data.cdc.gov/Behavioral-Risk-Factors/Behavioral-Risk-Factor-Surveillance-System-BRFSS-P/dttw-5yxu

[3] Chowell, G., Dahal, S., Bleichrodt, A., Tariq, A., Hyman, J. M., & Luo, R. (2024). SubEpiPredict: A tutorial-based primer and toolbox for fitting and forecasting growth trajectories using the ensemble n-sub-epidemic modeling framework. Infectious Disease Modelling, 9(2), 411-436. https://doi.org/10.1016/j.idm.2024.02.001
