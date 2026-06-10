# Victoria Landfill Levy Rates (1992–2024)

## Overview

This repository contains a historical dataset of Metropolitan Municipal Landfill Levy rates in Victoria, Australia, covering the period from 1992–93 to 2023–24.

Although landfill levy rates are published by government agencies and regulatory bodies, they are not available as a single machine-readable dataset covering the full historical period. To support reproducible analysis, the data in this repository was compiled from publicly available reports, policy documents, budget papers and EPA publications.

The dataset was created for a data visualisation project examining the relationship between landfill pricing, waste disposal and resource recovery policy in Victoria.

## Repository contents

### epa_levy_rates.csv

The main dataset containing annual Metropolitan Municipal Landfill Levy rates.

| Variable       | Description                                        |
| -------------- | -------------------------------------------------- |
| financial_year | Victorian financial year                           |
| levy_rate      | Landfill levy rate in Australian dollars per tonne |

### epa_levy_rates_metadata.csv

A companion file documenting the source used for each observation in the dataset.

| Variable            | Description                                        |
| ------------------- | -------------------------------------------------- |
| financial_year      | Victorian financial year                           |
| levy_rate           | Landfill levy rate in Australian dollars per tonne |
| source_organisation | Organisation responsible for the source            |
| source_document     | Publication used to identify the value             |
| page_or_table       | Relevant page, table or section                    |

## Data sources

The dataset was compiled using publicly available material from:

* EPA Victoria
* Victorian Auditor-General's Office (VAGO)
* Victorian Parliamentary Budget Office (PBO)
* Municipal Association of Victoria (MAV)
* Victorian local government publications
* Other Australian government and regulatory reports that contained historical Victorian levy information

The metadata file records the source used for each value so that the dataset can be reviewed and reproduced.

## Method

The historical levy series was reconstructed because no consolidated public dataset could be located.

Rates were extracted from government reports and regulatory publications, then organised into a consistent annual time series. Where possible, values were checked against multiple sources. Particular attention was given to years associated with major policy changes, including the 2010 landfill levy reform and the Recycling Victoria reforms introduced from 2020 onwards.

## Data quality

This dataset should be considered a research compilation rather than an official government release.

Every value included in the dataset is linked to a documented source. A metadata table has been provided to improve transparency and allow users to trace individual observations back to the original publication.

The dataset is intended for research, teaching and data visualisation purposes. Users requiring authoritative regulatory information should consult the original government publications.

## Use of Generative AI

Google Gemini Deep Research was used to assist in locating relevant reports and historical source material.

All data compilation, source checking, dataset construction and analysis were completed by the repository author.

## Citation

Author. (2026). *Victoria Landfill Levy Rates (1992–2024): Historical dataset compiled from publicly available government sources*. GitHub repository.

## Disclaimer

This repository is an independent compilation of publicly available information and is not an official publication of the Victorian Government or EPA Victoria.
