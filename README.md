# semester-project
# CISC7204 Team 03 — Hong Kong Housing Price Changes and First-Marriage Patterns

This submission includes a reproducible six-step analysis of annual data, the complete datasets, an executed Jupyter Notebook with chart evaluations in Markdown, a code manual, visualizations, and a full PDF report.

The study covers 1997–2025. Observations from 1995 and 1996 serve as baseline data for calculating annual changes and lagged variables. The submission was packaged on November 26, 2026, using the data snapshot downloaded on November 6, 2026.

## Deliverables

| Requirement | Files and directories |
| --- | --- |
| 1. README and installation guide | This README and [`requirements.txt`](requirements.txt) |
| 2. Complete datasets and documentation | [`data/raw/`](data/raw/), [`data/processed/`](data/processed/), [`data/README.md`](data/README.md), [`data/variable_dictionary.csv`](data/variable_dictionary.csv), and [`research/source_register_v2.json`](research/source_register_v2.json) |
| 3. Jupyter Notebook | [`Housing_Marriage_Analysis.ipynb`](Housing_Marriage_Analysis.ipynb), with saved outputs and charts |
| 4. Code manual and scripts | [`docs/CODE_MANUAL.md`](docs/CODE_MANUAL.md), [`analysis/`](analysis/), and [`research/prepare_data_v2.py`](research/prepare_data_v2.py) |
| 5. Visual materials | [Full PDF report](reports/Full_Analysis_Report_V2.pdf), [main figures](outputs_v2/figures/), [appendix](outputs_v2/appendix/), [six-step presentation](outputs_v2/汇报版_六步主线.html), and [visual guide](docs/VISUAL_GUIDE.md) |
| 6. Complete project folder | The submission archive extracts to a single top-level folder named `CISC7204_Team03_Submission`. |
| 7. Public GitHub repository | [Team 03 public repository](https://github.com/bccyclwy/CISC7204-Team03-Housing-and-First-Marriage), owned by `bccyclwy`. The link is also recorded in `GitHub_URL.txt` in the original submission package. |

## View the Results Without Installing Python

- Open the [full PDF report](reports/Full_Analysis_Report_V2.pdf) or download the [HTML analysis report](outputs_v2/分析结果报告_v2.html) and open it in a browser.
- The [HTML notebook reading copy](reports/Notebook_Reading_Copy.html) provides an offline view of all Markdown explanations and saved chart outputs. Use the `.ipynb` file to rerun the analysis.
- Open the [executed notebook](Housing_Marriage_Analysis.ipynb) in GitHub or Jupyter to read the five numbered evaluation points provided for each chart.

The HTML files contain embedded figures, and the notebook includes saved execution outputs.

## Set Up Python 3.12

Python 3.12 is recommended. Run these commands from the project root directory. Enclose any path that contains spaces in quotation marks.

### macOS and Linux

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --prefix .venv --name cisc7204 --display-name "Python CISC7204"
python -m jupyterlab
```

### Windows PowerShell

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --prefix .venv --name cisc7204 --display-name "Python CISC7204"
python -m jupyterlab
```

In JupyterLab, open `Housing_Marriage_Analysis.ipynb`, select the **Python CISC7204** kernel, and choose **Restart Kernel and Run All Cells**. The first code cell locates the project root. Later cells rebuild the annual dataset and generate the statistical tables and figures. Once the dependencies are installed, the analysis can run offline without API keys or GitHub or Moodle credentials.

## Reproduce the Analysis from the Command Line

From the project root, run the following commands in order.

```bash
python research/prepare_data_v2.py
python analysis/run_analysis_v2.py
python analysis/build_report_v2.py
```

These commands regenerate the annual dataset, nine main figures, six supplementary figures, CSV files with the main regression and sensitivity results, and the HTML report from the bundled raw data. The PDF is a report snapshot and must be updated separately. To confirm a fresh notebook run, restart the kernel and execute all cells.

To validate the analysis, run:

```bash
python analysis/validate_v2.py
```

The validation script checks raw file hashes, annual variables, tied values, sample ranges, correlation coefficients, p-value adjustments, and the structure of the executed notebook. See the [validation summary](outputs_v2/appendix/validation_summary.json) for detailed results. The original submission package also records its packaging checks in `SUBMISSION_CHECK.json`.

## Findings and Limitations

The median age at first marriage increased over the study period. The share of first marriages among people aged 25–29 declined, while the share among those aged 30–34 increased.

The estimated short-run associations with housing price changes were sensitive to gender, the timing specification, and the study window. After Holm adjustment, none of the four main regressions using heteroskedasticity- and autocorrelation-consistent (HAC) standard errors reached the 5% significance level. The analysis describes associations in aggregate annual data and does not establish causality. The project reports all results and sensitivity specifications. Statistical significance was not used to select the study windows.

## Troubleshooting

- **Files cannot be found.** Extract the full archive before opening the notebook and start Jupyter from the project root.
- **A Python module is missing.** Check that the notebook is using the kernel associated with the environment where you installed `requirements.txt`.
- **The housing price XLS file cannot be read.** The analysis uses the bundled [`research/rvd_price_indices.xlsx`](research/rvd_price_indices.xlsx), an XLSX copy of the original XLS file. LibreOffice is not required.
- **The chart labels are in English.** The charts were prepared for the course presentation. The notebook and report provide Chinese explanations, and the five evaluation points for each chart appear in notebook Markdown cells.
- **You want to use a different data version.** Record the source and download date before replacing any inputs, then rerun the full analysis so all outputs reflect the same data version.

## Team 03 Public Repository

[Hong Kong Housing Price Changes and First-Marriage Patterns](https://github.com/bccyclwy/CISC7204-Team03-Housing-and-First-Marriage)

```bash
git clone https://github.com/bccyclwy/CISC7204-Team03-Housing-and-First-Marriage.git
cd CISC7204-Team03-Housing-and-First-Marriage
```

After cloning, follow the setup and reproduction steps above. The team repository mirrors the submission folder and excludes local virtual environments, caches, and authentication credentials.
