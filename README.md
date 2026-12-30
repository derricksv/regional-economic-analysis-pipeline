# Regional Economic Analysis Pipeline


## Overview
This repository contains a reproducible R data pipeline designed to analyze structural economic shifts 
across 11 key sectors over a 40-year longitudinal span (1980s–2020s). Originally developed during an 
economic research internship with the City of The Dalles, this pipeline processes census and municipal 
economic indicators to inform resource allocation and regional development strategies.


## Data Privacy & Confidentiality
The original raw data used in this analysis contains confidential municipal economic figures protected 
by Non-Disclosure Agreements (NDAs). Therefore, the raw source files are **not** included in this public 
repository. 


To ensure full reproducibility without compromising data privacy, this repository includes a 
**Synthetic Mock Data Generator** (`00_generate_mock_data.R`). This script generates a structurally 
identical dataset that allows the entire analysis pipeline to run on any computer. Importantly, the 
mock code is a much smaller sample than what was initially used for analysis, but offers a 
methodological parallel to my original work. 


## Project Structure
regional-economic-analysis-pipeline/
├── .Rproj # RStudio Project file (configures relative paths)
├── README.md # Project documentation
├── scripts/
│ ├── 00_generate_mock_data.R # Generates synthetic data for reproducibility
│ └── 02_sector_analysis.R # Core pipeline: growth-rate, ratio, and trend analyses
├── data/
│ └── raw/ # Populated automatically by 00_generate_mock_data.R
└── outputs/ # Generated sector-specific CSV reports


## How to Run This Pipeline
1. **Clone or Download** this repository to your local machine.
2. **Open the Project** in RStudio by double-clicking the `.Rproj` file. This automatically configures 
your working directory and relative paths.
3. **Install Dependencies**:
   ```r
    install.packages(c("tidyverse", "here")) 
4. **Generate Mock Data**: Run `scripts/00_generate_mock_data.R`. This will create the necessary `data/raw/` 
directory and the synthetic CSV file.
5. **Run Analysis**: Run `scripts/02_sector_analysis.R`. This will process the data and export 11 
sector-specific CSV files into the `outputs/` folder.


## Methodology & Metrics
For each economic sector, the pipeline calculates the following longitudinal metrics to evaluate long-term 
economic trends:
Absolute Change: Net difference in value between the 2020s and 1980s.
Percent Change: Relative growth or decline over the period.
Slope Estimate: Average annual rate of change (linear approximation).
Ratio Comparison: Multiplicative growth factor.
Annualized Growth Rate: The geometric mean annual rate of change. (Note: While mathematically structured as a geometric average, this is not treated as a continuous financial compounding rate, given the macroeconomic volatility and structural shifts inherent in a four-decade span.)


## Dependencies
R (>= 4.0.0)
tidyverse (for data manipulation and functional programming via purrr)
here (for robust, cross-platform file path management)







   
   
