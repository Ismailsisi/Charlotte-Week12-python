# \# Project 1 — Well Performance / NPT Dashboard: Kickoff Charter

#

# \### Operational decision and target user

#

# The project aims to support well-performance monitoring by helping petroleum engineers and production operations teams identify production trends, compare well performance and investigate possible non-productive time (NPT) patterns.

#

# The target users are petroleum engineers, production engineers and operations personnel.

#

# \### Three investigable questions

#

# 1\. How does oil and water production change over time across different wells?

# 2\. Which wells show relatively low or declining production performance?

# 3\. What production and operational information is available to investigate possible NPT events, and what additional data is required?

#

# \### Data source and licence (link, version, download date)

#

# \*\*Initial educational dataset:\*\*

# \- File: `production\_operations\_case\_SYNTHETIC.csv`

# \- Source: Charlotte Week 12 Class 4 educational materials.

# \- Type: Synthetic training dataset.

# \- Version: As supplied in the Class 4 materials.

# \- Download date: Not separately recorded.

#

# \*\*Planned authentic data source:\*\*

# \- Equinor Volve Data Sharing: https://www.equinor.com/energy/volve-data-sharing

# \- Standardized Volve Production Dataset: https://zenodo.org/records/24270845

#

# The authentic dataset version, download date and licence will be recorded after obtaining and checking the dataset documentation.

#

# \### Required variables and units

#

# \- Date/time — date or timestamp.

# \- Well identifier — well ID.

# \- Oil production rate — barrels per day (BPD).

# \- Water production rate — barrels per day (BPD).

# \- Gas production rate — unit to be verified from the source.

# \- Operating status — categorical variable, if available.

# \- Choke setting — percentage, if available.

# \- Bottom-hole pressure — psi, if available.

# \- Temperature — °C, if available.

#

# \### Data quality / alignment checks

#

# \- Check missing values and duplicate records.

# \- Verify date and timestamp formats.

# \- Check well identifiers and record consistency.

# \- Confirm measurement units and variable definitions.

# \- Check production values for unusual or inconsistent observations.

# \- Verify that timestamps and well identifiers match before combining datasets.

#

# \### NPT/failure taxonomy and ground-truth availability

#

# The initial synthetic dataset contains operating status and event-note fields. However, these do not provide independently verified real-world NPT or failure labels.

#

# A reliable NPT classification system and ground-truth event records have not yet been established. Authentic event records and operational documentation will be required before classifying or measuring actual NPT.

#

# \### Two candidate KPIs and their exact definitions

#

# 1\. \*\*Average daily oil production rate per well:\*\* Sum of valid recorded daily oil production rates divided by the number of valid daily observations for that well, expressed in BPD.

#

# 2\. \*\*NPT percentage:\*\* (Total verified non-productive time / Total scheduled operating time) × 100.

#

# The NPT KPI can only be calculated when reliable NPT event durations and scheduled operating-time records are available.

#

# \### Constraints, risks and what cannot yet be concluded

#

# \- The initial dataset is synthetic and cannot establish actual field performance.

# \- The availability of authentic operational variables must be verified.

# \- The standardized production-only Volve release does not automatically provide choke settings, bottom-hole pressure, temperature or NPT/failure labels.

# \- Missing values and incompatible timestamps may affect analysis.

# \- Production changes alone cannot establish the cause of a well's performance decline.

# \- Actual NPT cannot be calculated without verified event records and duration information.

#

# \### First GitHub issue and next milestone

#

# \*\*First GitHub issue:\*\* Inspect and document the authentic Volve dataset, including its source, licence, available variables, measurement units and data-quality limitations.

#

# \*\*Next milestone:\*\* Obtain an appropriate authentic dataset, validate its structure and quality, and prepare the initial well-performance analysis using Python, Pandas, Excel, SQL and Git. Git.

