# AI crop growth tool survey analysis

Code and data for the survey analysis in the manuscript for "Designing fit-for-purpose AI-enabled decision support: A Responsible, Application-Driven approach to crop modelling". The repository has two parts:

| Folder | What it reproduces | Data | Do the numbers match the manuscript? |
|---|---|---|---|
| [`synthetic/`](synthetic) | The analysis **pipeline** behind Figures 2 and 3 | Synthetic | **No.** This is provided to show the same processing and layout as the manuscript, but uses synthetic values. |
| [`real/`](real) | The **reliability** values for the qualitative coding (human–human and human–Copilot) | Real codes, with participant responses removed | **Yes** |

> [!IMPORTANT]
> **No participant responses are included in this repository.**
>
> - In `synthetic/`, every survey response is synthetic. The notebooks produce figures and tables
>   with the same structure, layout and processing steps as the manuscript, but the numbers
>   will not match it and should not be read as findings.
> - In `real/`, the workbooks hold the codes applied by the coders. Wherever a coder had quoted
>   a participant's response next to a code, the quote has been replaced with the word `text`.
>   Only code IDs and the coders' own annotations remain (for example `skip` or `implied`).
>

The survey had 17 participants.

## Repository structure

```
.
├── synthetic/                                Figures 2 and 3 pipeline (synthetic data)
│   ├── data/
│   │   ├── survey_cleaned_synthetic.xlsx      synthetic closed-ended responses (input to Figure 2)
│   │   ├── survey_with_codes_synthetic.xlsx   synthetic free-text responses with codes (input to Figure 3)
│   │   └── ai-crop-growth-tool_codebook.xlsx         codebook: Code ID, Parent Theme, Code, Definition
│   │                                          (the real codebook; also used by real/)
│   ├── notebooks/
│   │   ├── figure2_survey-responses.ipynb
│   │   ├── prepare_content-analysis-data.ipynb
│   │   └── figure3_content-analysis_sankey.ipynb
│   └── outputs/                               files produced from the synthetic data
├── real/                                     coding reliability (real codes, responses removed)
│   ├── data/
│   │   ├── survey_cleaned_codes_coder1.xlsx
│   │   ├── survey_cleaned_codes_coder2.xlsx
│   │   ├── survey_human-ai-codes-combined_responses-removed.xlsx
│   │   └── survey_human-ai-codes-combined_cleaned_responses-removed.xlsx
│   ├── notebooks/
│   │   ├── reliability_icr.ipynb
│   │   └── reliability_copilot-vs-resolved-human.ipynb
│   └── outputs/                               reliability tables
├── requirements.txt
├── LICENSE                                   MIT licence (code)
└── LICENSE-DATA                              CC BY 4.0 licence (data, codebook, figures, tables)
```

## Getting started

Requires Python 3.11 (tested with 3.11.9).

```bash
python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
```

Open the notebooks in JupyterLab, Jupyter Notebook or VS Code, and run each one from top to
bottom (*Restart & Run All*).

Every notebook finds its files relative to the working directory, so it must be run with its
own `notebooks/` folder as the working directory. This is the default in JupyterLab, Jupyter
Notebook and VS Code. Each notebook sets its paths in its first code cells:

```python
PROJECT_DIR = Path.cwd().parent        # synthetic/ or real/
DATA_DIR = PROJECT_DIR / "data"
OUTPUT_DIR = PROJECT_DIR / "outputs"
```

The `real/` notebooks also read the shared codebook from `synthetic/data/`.

## Part 1: Figures 2 and 3 (`synthetic/`, synthetic data)

### What the pipeline does

1. **Closed-ended responses (Figure 2).** Counts of participant responses to the familiarity,
   usefulness and timing questions, shown as a slope chart, a heatmap and diverging stacked bar
   charts.
2. **Open-ended responses (Figure 3).** Free-text answers were coded by hand against a
   codebook. The notebooks parse the coded cells into one row per code mention, look up each
   code's parent theme, count code frequency and co-occurrence, and draw a Sankey diagram
   linking stakeholder role → parent theme → code.

### Notebooks and what they produce

| Notebook | Reads | Writes (to `synthetic/outputs/`) | Manuscript figure |
|---|---|---|---|
| `figure2_survey-responses.ipynb` | `survey_cleaned_synthetic.xlsx` | `fig_familiarity_slope.png` (2a), `fig_use_timeline_heatmap.png` (2b), `fig_divergent_2c.png` (2c), `fig_divergent_2d.png` (2d), `fig_combined_panel.png` (all panels) | Figure 2 |
| `prepare_content-analysis-data.ipynb` | `survey_with_codes_synthetic.xlsx`, `ai-crop-growth-tool_codebook.xlsx` | `survey_code_mentions.xlsx` (sheets *Full Text Index* and *Code Frequency*), `code_co-occurrence.xlsx` | Input to Figure 3; code co-occurrence |
| `figure3_content-analysis_sankey.ipynb` | `outputs/survey_code_mentions.xlsx` | `fig_sankey_role_theme_code.png` | Figure 3 |

**Run order:** `prepare_content-analysis-data.ipynb`, then
`figure3_content-analysis_sankey.ipynb`, which reads the file written by the first.
`figure2_survey-responses.ipynb` does not depend on the other two.

The files already in `synthetic/outputs/` were produced from the synthetic data, so you can compare
them with your own run.

### About the synthetic data

- The synthetic workbooks have the same columns, response options and coding conventions as the
  real survey exports used in the manuscript.
- The values are not derived from real responses. Free-text answers are placeholder text.
- The coding convention used in the `Final code decision` columns (codes such as `C11`, groups
  of codes sharing a comment, etc.) is documented in `prepare_content-analysis-data.ipynb`.

## Part 2: Coding reliability (`real/`, real codes)

These notebooks recalculate the reliability values reported in the manuscript from the real
coding workbooks. Running them reproduces the workbooks in `real/outputs/` exactly, so you can
compare your own run with those files.

### How codes are read from a cell

Both notebooks use the same parser (`parse_codes`). It keeps only Code IDs listed in the
codebook (including the standalone timing code `T`), expands ranges such as `C4-C7`, and
treats en and em dashes as hyphens. Everything else in a cell, including the `text`
placeholders, is ignored.

A **coding unit** is one cell: one row of the workbook in one coding block (`Code`, `Code2`,
…). A participant (`Id`) can span several rows. Units where no coder applied any code are
excluded.

### Data

| File | Contents |
|---|---|
| `survey_cleaned_codes_coder1.xlsx`, `survey_cleaned_codes_coder2.xlsx` | Codes applied independently by each of the two human coders |
| `survey_human-ai-codes-combined_responses-removed.xlsx` | For each of the paired coding blocks: the human code, the Microsoft Copilot code, and the final code decision |
| `survey_human-ai-codes-combined_cleaned_responses-removed.xlsx` | Final code decisions for all coding blocks, including the four *Use Other* blocks (first data row holds question numbers) |

### Notebooks and what they produce

| Notebook | Reads | Writes (to `real/outputs/`) |
|---|---|---|
| `reliability_icr.ipynb` | The two coder workbooks, the codebook | `icr_results.xlsx` (per-code agreement and Cohen's kappa, disagreements, coding units, codebook coverage) |
| `reliability_copilot-vs-resolved-human.ipynb` | Both combined workbooks, the codebook | `copilot-vs-resolved-human_reliability.xlsx` (overall and per-code agreement, precision, recall, F1, disagreements, adjudication of disagreements, final code frequencies) |

The two notebooks are independent and can be run in either order.

### Counting rules

A code can be applied more than once in the same cell. All agreement and reliability measures
count **presence**: a code applied more than once in the same cell counts once. This applies to
per-code agreement, Cohen's kappa, precision, recall, F1 and exact code-set agreement in both
notebooks, to the disagreement lists in both output workbooks, and to the adjudication detail
and summary in `copilot-vs-resolved-human_reliability.xlsx`.

The final code frequencies are the exception. The *Complete final assignments* and *Complete
final frequencies* sheets count **every application**, so a code applied twice in one cell
counts twice. The code lists in the *Coding units* and *Complete final units* sheets also show
each code as many times as it was applied.

### About the Copilot coding

The Copilot codes were produced once and are stored in the workbook. They cannot be
regenerated exactly, because Copilot's output varies between runs and versions. These
notebooks reproduce the **comparison** of the stored codes, not the Copilot coding itself.
The Copilot coding procedure is described in the manuscript.

## Citation

Manuscript under review; citation will be added on publication.

## Licence

- Code (notebooks): [MIT License](LICENSE).
- Data, codebook, figures and tables (`synthetic/data/`, `synthetic/outputs/`, `real/data/`,
  `real/outputs/`): [CC BY 4.0](LICENSE-DATA).

