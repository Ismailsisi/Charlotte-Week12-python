\# Week 12 Class 4 — Investigation



\## Analytical question



How do oil and water production trends vary across the four wells, and how do production measurements differ between RUN and DOWN operating statuses in the synthetic energy-production dataset?



\## Data source, version and licence



The primary dataset used is `production\_operations\_case\_SYNTHETIC.csv`, located in `dayfour/03\_DATA/`.



This is a simulated educational dataset, not authentic field data. Its records and operational conditions were created for training purposes.



The planned authentic data sources for further investigation are:



\- Equinor Volve Data Sharing: https://www.equinor.com/energy/volve-data-sharing

\- Standardized Volve Production Dataset: https://zenodo.org/records/24270845



The actual data version and licence must be verified from the downloaded dataset documentation before using authentic Volve data.



\## Steps to reproduce



1\. Open the Class 4 notebook: `dayfour/04\_LAB/Class4\_Energy\_EDA\_STARTER.ipynb`.

2\. Ensure the required Python libraries are installed.

3\. Install dependencies:



&#x20;  `python -m pip install -r requirements.txt`



4\. Ensure the dataset is available in `dayfour/03\_DATA/`.

5\. Run the notebook cells in order to reproduce the analysis and plots.



\## Evidence-backed findings



1\. \*\*Dataset coverage:\*\* The dataset contains 120 records and 9 columns covering four wells, production measurements and operational variables.



2\. \*\*Missing values:\*\* Choke percentage has 1 missing value, bottom-hole pressure has 1, temperature has 4, and event notes have 116 missing values.



3\. \*\*RUN and DOWN comparison:\*\* There are 116 RUN records and 4 DOWN records. Average oil production is 622.13 BPD during RUN records and 0.00 BPD during DOWN records. Average water production is 132.48 BPD during RUN records and 0.00 BPD during DOWN records.



\## Limitations and alternative explanations



\- The dataset is synthetic and does not represent verified real-world field measurements.

\- Missing operational measurements and event notes limit the investigation of operational events.

\- The difference between RUN and DOWN production values reflects the simulated dataset and should not be treated as proof of real-world shutdown behaviour.

\- The observed patterns do not establish causal relationships between operational variables and production.



\## AWS scenario reflection



The analysis demonstrates how production data can be explored to identify trends, compare operating conditions and highlight missing information. In an AWS-based production monitoring scenario, cloud storage and data-processing services could support the organisation and analysis of larger operational datasets. Authentic data validation, access permissions and data quality checks would be necessary before operational use.



\## GitHub Pull Request URL



To be added after creating and opening the Class 4 GitHub Pull Request.

