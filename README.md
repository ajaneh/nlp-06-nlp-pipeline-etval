# Module 6: Screening an arXiv Abstract with spaCy

**Alex Heyert | November 2026**

[![Python 3.14](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](pyproject.toml)
[![CI](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/actions/workflows/ci-python-zensical.yml/badge.svg)](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/actions/workflows/ci-python-zensical.yml)
[![Documentation](https://img.shields.io/badge/docs-site-blue?logo=github)](https://ajaneh.github.io/nlp-06-nlp-pipeline-etval/)
[![uv managed](https://img.shields.io/badge/uv-managed-DE5FE9)](https://docs.astral.sh/uv/)
[![ty type checked](https://img.shields.io/badge/ty-type_checked-2F80ED)](https://docs.astral.sh/ty/)
[![Zensical docs](https://img.shields.io/badge/Zensical-docs-purple)](https://zensical.org/)
[![MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![Check Links](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/actions/workflows/links.yml/badge.svg?branch=main)](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/actions/workflows/links.yml)

## Project Overview

The custom EVTAL pipeline extends the example's token frequency analysis.
It uses spaCy and cue words to identify sentences for the research
question, method, and main finding. Each field has a separate word cloud.

## Data

The source is the [arXiv abstract from Module 5](https://arxiv.org/abs/2505.16231),
*Modern Earth-like Chemical Disequilibrium Biosignatures Are Challenging
To Constrain Through Spectroscopic Retrievals*. One row in the CSV
represents one paper. It includes the metadata, original and cleaned
abstract, vocabulary measures, and the three extracted abstract roles.

## Approach

The project uses an Extract, Validate, Transform, Analyze, and Load
(EVTAL) pipeline.

1. **Extract.** Request the arXiv page and save the HTML.
2. **Validate.** Check that the page has the expected metadata and abstract.
3. **Transform.** Clean the abstract for token counts and identify candidate
   sentences for the research question, method, and main finding.
4. **Analyze.** Plot the ten most frequent abstract tokens and create a
   separate word cloud for each role.
5. **Load.** Save the paper record and derived fields to CSV.

### spaCy sentence extraction

The pipeline uses `en_core_web_sm` to segment the abstract. Cue phrases
such as `were used to` and `found that` can match anywhere in the
abstract. The CSV preserves the selected sentences verbatim.

## Results

First sentence of each field, copied verbatim from [`custom_processed.csv`](data/processed/custom_processed.csv).

| CSV field | First sentence from the CSV |
| --- | --- |
| `research_question` | The main goal of this study was to explore the detectability of chemical disequilibrium for a modern Earth-like analog. |
| `method` | Atmospheric retrievals coupled to a thermodynamics model were used to determine posterior distributions for the available Gibbs free energy given simulated observations at various noise levels. |
| `main_finding` | In reflected light, chemical disequilibrium signals were difficult to detect and limited by the constraints on the CH4 abundance, which was challenging to constrain for a modern Earth case with simulated observations spanning ultraviolet through near-infrared wavelengths with V-band SNRs of 10, 20, and 40. |

![Bar chart of the ten most frequent cleaned tokens in the abstract](docs/images/custom_top_tokens.png)

The abstract had 156 cleaned tokens and 116 unique tokens.
[See the three word clouds](docs/index.md#7-results).

### Output files

- `data/raw/custom_raw.html` contains the original HTML.
- `data/processed/custom_processed.csv` contains the processed record.
- `data/processed/custom_top_tokens.png` shows the top ten tokens.
- The three role clouds are saved under `data/processed/` as
  `custom_research_question_wordcloud.png`, `custom_method_wordcloud.png`,
  and `custom_main_finding_wordcloud.png`.
- The pipeline also saves all four figures to `docs/images/` for the report.

## Verification

I ran the pipeline with saved arXiv HTML and checked the three CSV fields
and their visuals. The excerpts above match the first sentences in the CSV.

```shell
uv run python -m pytest
uv run python -m zensical build
```

## Project Documentation

The [hosted documentation](https://ajaneh.github.io/nlp-06-nlp-pipeline-etval/)
covers the Phase 4 change, the sentence extraction experiment, and what
the three role clouds show.

## CI/CD and GitHub Actions

- [Python and documentation checks](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/actions/workflows/ci-python-zensical.yml)
- [Documentation deployment](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/actions/workflows/deploy-zensical.yml)
- [Link checks](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/actions/workflows/links.yml)

## Run the Project

Install [Git](https://git-scm.com/) and [uv](https://docs.astral.sh/uv/getting-started/installation/). Then run these commands in order. The pipeline needs access to arXiv.

```powershell
git clone https://github.com/ajaneh/nlp-06-nlp-pipeline-etval.git
cd nlp-06-nlp-pipeline-etval
uv sync --locked
uv run python -m custom_nlp.pipeline_web_html
```

## Developer Reference

Follow the
[Professional Python Workflow Guide](https://denisecase.github.io/pro-analytics-02/)
for **detailed instructions and troubleshooting**.

### Initialize and Update the Python Environment

With the project open in VS Code, open a VS Code terminal.
Paste each command and hit Enter or Return after to run it.

```shell
uvx pup-clean --delete
uv self update
uv python pin 3.14
uv python install
uv lock --upgrade
uv sync
uv audit
```

### Set Up and Run Git Hooks

Set up and run the git hooks to perform
basic checks automatically before
any changes get pushed to GitHub.

In the VS Code terminal,
paste each command and hit Enter or Return after to run it.

```shell
uvx prek install --force
uvx prek update --freeze --cooldown-days 7

git add -A
uvx prek run --all-files
# repeat if changes were made
uvx prek run --all-files
```

### Run Common Chores

Run linters, formatters, type checks, tests, and
build the documentation.

```shell
uv run ruff check . --fix
uv run ruff format .

uv run ty check
uv run python -m pytest
uv run python -m zensical build
```

### Git add-commit-push to GitHub

After making useful changes, save your work to GitHub.

```shell
git add -A
git commit -m "describe your changes in quotes"
git push -u origin main
```

## Developer Notes

- Use the **UP ARROW** and **DOWN ARROW** in the terminal to scroll through past commands.
- Use `CTRL+f` to find (and replace) text within a file.

## Developer Tools

This project uses professional Python tools to support development,
testing, documentation, and code quality.

- [uv](https://docs.astral.sh/uv/) - Python environments and dependencies.
- [Ruff](https://docs.astral.sh/ruff/) - Python linting and formatting, configured in [.ruff.toml](.ruff.toml).
- [ty](https://docs.astral.sh/ty/) - Python type checking.
- [pytest](https://docs.pytest.org/) - automated Python testing, configured in [.pytest.toml](.pytest.toml).
- [prek](https://prek.j178.dev/) - Git hooks and automated checks, configured in [prek.toml](prek.toml).
- [Zensical](https://zensical.org/) - project documentation, configured in [zensical.toml](zensical.toml).

## Links

- [Project documentation site](https://ajaneh.github.io/nlp-06-nlp-pipeline-etval/)
- [Report source](docs/index.md)
- [Example project](https://github.com/denisecase/nlp-06-nlp-pipeline)
- [Data source on arXiv](https://arxiv.org/abs/2505.16231)
- [Citation](CITATION.cff)
- [License](LICENSE)

### Project files

- [Project settings and dependencies](pyproject.toml)
- [Custom pipeline](src/custom_nlp/pipeline_web_html.py)
- [Source URL and output settings](src/custom_nlp/config.py)
- [Transform stage and role extraction](src/custom_nlp/stage03_transform.py)
- [Analyze stage and visuals](src/custom_nlp/stage04_analyze.py)
- [Smoke test](tests/test_smoke.py)
- [Documentation configuration](zensical.toml)
