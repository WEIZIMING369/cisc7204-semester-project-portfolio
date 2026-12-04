# CISC7204 Semester Project Portfolio

Wei Ziming · Class K · Team 05 · 2026–2027 Semester 1

- [Live personal portfolio](https://weiziming369.github.io/cisc7204-semester-project-portfolio/)
- [Team 05 project repository](https://github.com/MC66129/CISC7204-Class-K-Team-05-Final-Project)
- [Individual technical demonstration](https://youtu.be/gyfAR7ww1dQ)

This portfolio documents my coordination, presentation, written Q&A and report contributions to our study of road conditions, population density and recorded collision severity. The team repository remains the source of record for the shared analysis.

This site uses a single static HTML file. Open `index.html` locally to preview it.

## Research question and approach

Does the difference in the share of fatal or serious recorded injury collisions (KSI) between wet or damp roads and dry roads vary across population-density quartiles? The team harmonised small-area codes to 2021 Lower-layer Super Output Areas, joined ONS density, compared KSI proportions, and fitted logistic models to estimate adjusted wet-minus-dry differences. The density comparisons use the included England and Wales records. The data cover 2021–2025.

## Data sources and reuse

- [DfT STATS19 road safety open data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data) provides collision severity, surface conditions and recorded weather.
- [ONS Lower-layer Super Output Area population density](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/datasets/lowersuperoutputareapopulationdensity) supplies mid-2024 density estimates. [The ONS best-fit geography lookup](https://services1.arcgis.com/ESMARspQHYMw9BZ9/arcgis/rest/services/LSOA11_LSOA21_LAD22_EW_LU_v2/FeatureServer/0) links 2011 and 2021 area codes.
- The team archive’s download manifest records the sources under [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). The data are credited to the Department for Transport and the Office for National Statistics. This portfolio contains aggregate outputs from the team notebook.

## Findings and limitations

- The observed wet-minus-dry gap was −1.47 percentage points in Q1 and +1.84 points in Q3 ([original chart](images/fig02_surface_by_density.png), [source table](results/table04_surface_by_density.csv)).
- After adjustment the Q1 estimate was −3.29 percentage points and Q3 was +0.67. The adjusted intervals for Q2 and Q3 included zero ([original chart](images/fig03_adjusted_risk.png), [source table](results/table14_risk_difference_comparison.csv)).
- These estimates describe severity among recorded injury collisions. There are no travel-exposure denominators for a per-trip risk estimate. The density join excludes Scotland, and the comparisons are observational.

## Reproduce the analysis

**Starting from a GitHub clone?** The team repository omits the raw and processed CSVs. For the exact submission data, get the final project archive through the course materials and run from its extracted root.

1. Clone the [team repository](https://github.com/MC66129/CISC7204-Class-K-Team-05-Final-Project) or extract the final project archive supplied for the course. The course archive includes the original raw and processed inputs.
2. From the extracted project root, install the team dependencies with `python -m pip install -r requirements.txt`. The [team requirements file](https://github.com/MC66129/CISC7204-Class-K-Team-05-Final-Project/blob/HEAD/requirements.txt) lists pinned package versions. Use a compatible Python environment.
3. For a GitHub clone without the data files, run the team’s `python tools/fetch_data.py` and `python tools/fetch_lookup.py`, followed by `python tools/build_dataset.py` and `python tools/validate_data.py`. The providers may update rolling downloads. Use the course archive for the exact input snapshot.
4. Execute `python -m analysis.run_analysis` from that root, or use Restart and Run All in `notebooks/01_team05_analysis.ipynb`. The batch command writes results under `analysis/outputs/`. Compare figures 02 and 03 and tables 04 and 14 with the outputs linked above.

## Peer feedback and revision

> Ziming — nice portfolio. The repo held up when I checked it: `table14` makes the crude → minimal → full shift readable in one table, and being explicit that speed/light/urban–rural may sit downstream of surface stops the adjusted numbers being read as a total effect. Only friction was reproducing it from a clone, since the CSVs are gitignored even though section 3 says the raw data are included — worth a one-line pointer to the course archive.

**Change made:** Added a note at the start of the reproduction guide that directs reviewers who clone the repository to the course archive for the exact CSVs.

**Commit message:** `Clarify course archive access after peer review`
