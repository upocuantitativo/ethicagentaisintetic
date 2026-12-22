# Beyond the founder: An empirical taxonomy of synthetic and agentic entrepreneurial entities

Data and code for the article by Manuel Chaves-Maza ([ORCID 0000-0003-2420-8378](https://orcid.org/0000-0003-2420-8378)), accepted for publication in the *Journal of Entrepreneurship, Management and Innovation* (JEMI).

The article cites commit `95ee353` of this repository.

Project website: https://upocuantitativo.github.io/ethicagentaisintetic/

## Data

| File | Content |
| --- | --- |
| `analysis/audit_dataset.csv` | Case-level audit dataset, one row per candidate entity, including those excluded from the analysis |
| `analysis/consort_flow.csv` | Sample flow |
| `analysis/registry_verdicts.csv` | Registry-verification verdicts |
| `analysis/evidence_urls.csv` | Public evidence links by entity |
| `analysis/results_v2.json` | Results reported in the article |
| `synthco_data.json` | Research workbench export, input to the dataset builder |

`analysis/entities_unified.csv` and `analysis/results.json` belong to an earlier version of the analysis and are kept for comparison.

## Code

| File | Purpose |
| --- | --- |
| `analysis/build_audit_dataset.py` | Builds the audit dataset and the sample flow |
| `analysis/run_analysis_v2.py` | Runs the analysis reported in the article |
| `analysis/make_figures_r1.py` | Generates the figures |
| `index.html`, `impeccable-fix.css` | Project website |

`analysis/run_analysis.py` and `analysis/make_figures.py` are the earlier version of the pipeline. The analysis was run with Python 3.13, scikit-learn 1.7 and SciPy 1.16 (random seed 42).

## License

- Code (the scripts in `analysis/` and the website code): MIT License, see [LICENSE](LICENSE).
- Data (the CSV and JSON files): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), see [LICENSE-DATA](LICENSE-DATA) for the files covered and how to cite them.
