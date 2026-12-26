# Forecasting US GDP: Do Complex Models Help?

We compared six models for forecasting US real GDP one quarter ahead. One of the simplest, an AR(2) on GDP growth, did best: its error was 33% lower than a random walk’s.

University project with a classmate for the Time Series and Forecasting course, MSc in Data Science for Economics, University of Milan, 2023–2024.

**See it:** [report (PDF)](Report.pdf) · [MATLAB live script](Code/empirical_project.mlx)

## Data

The data comes from FRED-QD, a large collection of quarterly US macroeconomic series. We used real GDP, inflation, the spread between 10-year and 3-month Treasury rates, and a factor that summarises the wider dataset.

## Method

Each model was re-estimated on a rolling window of 100 quarters and used to forecast the next one. This gave 134 forecasts per model, up to the third quarter of 2018.

## Results

RMSE is the typical forecast error, in billions of 2012 dollars. Lower is better.

| Model | What it uses | RMSE |
| --- | --- | --- |
| AR(2) | past GDP growth, 2 quarters | 79.57 |
| AR(4) | past GDP growth, 4 quarters | 80.38 |
| AR(4)-X | past GDP growth and the factor | 84.76 |
| VAR(1) | GDP growth, inflation and spread, 1 quarter | 84.99 |
| VAR(4) | GDP growth, inflation and spread, 4 quarters | 93.34 |
| Random walk | last GDP value only | 119.44 |

Every model beat the random walk, but adding variables did not improve on GDP’s own recent history.

## Scope

The comparison is based on RMSE alone, and AR(2) and AR(4) performed almost equally well. The script is here to be read: the Excel file it uses is not included.

## Tools

MATLAB.
