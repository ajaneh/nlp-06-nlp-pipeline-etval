# Web Mining and Applied NLP Project Report

Web Mining and Applied NLP | Project 06 | Alex Heyert | 2026 November

## Overview

This project introduces a complete
natural language processing pipeline
for analyzing text extracted from web documents.

The objective is to acquire HTML,
validate document structure,
extract and clean text,
engineer NLP features,
analyze vocabulary patterns,
and persist the results.

The project extends the earlier EVTL architecture
by introducing an explicit Analyze stage.

The resulting architecture is
Extract, Validate, Transform, Analyze, Load (EVTAL).

## Tools and Methods

The project uses:

- Python for pipeline orchestration and processing.
- Requests for retrieving HTML documents.
- BeautifulSoup for parsing and extracting HTML content.
- spaCy for tokenization and linguistic text processing.
- Pandas for structured data transformation.
- Token counts and type-token ratios for describing vocabulary.
- Matplotlib for token frequency visualizations.
- WordCloud for visual exploration of vocabulary.
- CSV for persistent output.
- Logging for execution records.
- Ruff, ty, and pytest for code verification.
- Zensical and GitHub Pages for published documentation.

The example retrieves an academic paper's
abstract page from arXiv.

The pipeline implements five stages:

- **Extract** - retrieve HTML and preserve the raw document.
- **Validate** - verify the expected HTML structure.
- **Transform** - extract metadata, clean text, and engineer NLP features.
- **Analyze** - compute token frequencies and create visualizations.
- **Load** - save the processed dataset to a CSV file.

The Transform stage uses spaCy
with the `en_core_web_sm` English language model.

The example calculates token counts,
unique token counts, type-token ratios,
and other derived text features.

The Analyze stage produces a token frequency chart
and a word cloud.

## Verification

A successful execution displays:

    Pipeline executed successfully!

The pipeline records execution details in a project log.

The following artifacts are created:

- `data/raw/case_raw.html` - original HTML document.
- `data/processed/case_processed.csv` - processed NLP dataset.
- `data/processed/case_top_tokens.png` - token frequency chart.
- `data/processed/case_wordcloud.png` - word cloud visualization.

These results demonstrate that the pipeline can
acquire, validate, transform, analyze,
and persist web text data.

Automated tests provide additional verification
of the pipeline's expected behavior.

## Small Technical Experiment

I changed the token frequency chart from 20 bars to 10 and ran the
custom pipeline on the [same arXiv paper I used in Module 5](https://arxiv.org/abs/2505.16231).
I expected `chemical` and `disequilibrium` to appear in the top 10
because both are central to the paper. Both appeared in the chart.
`chemical` occurred 6 times, while `disequilibrium` and `life` each
occurred 5 times.

Showing 10 terms makes the chart quicker to scan, but it leaves less
room for lower-ranked terms. Several tokens had the same count near
the cutoff.

## Interpretation

Natural language processing requires
more than extracting text from documents.

Text must be represented in ways
that support meaningful analysis.

Token frequencies describe recurring vocabulary,
while unique token counts and type-token ratios
provide measures of vocabulary diversity.

Visualizations help reveal dominant terms
and suggest questions for further investigation.

Preprocessing decisions affect these results.
Removing punctuation, normalizing text,
and filtering stopwords may reduce noise,
but can also remove meaningful linguistic information.

These techniques remain relevant
for inspectable NLP workflows,
even as modern language models provide
additional approaches to language understanding.

## Documentation Index

- **Home** - this landing page
- [**Project Instructions**](project-instructions.md)
- [**Glossary**](glossary.md)

## Project Links

- [GitHub Repository](https://github.com/ajaneh/nlp-06-nlp-pipeline-etvl)
- [Example Pipeline](https://github.com/ajaneh/nlp-06-nlp-pipeline-etvl/blob/main/src/nlp/pipeline_web_html.py)
- [Example Configuration](https://github.com/ajaneh/nlp-06-nlp-pipeline-etvl/blob/main/src/custom_nlp/config.py)
- [Transform Stage](https://github.com/ajaneh/nlp-06-nlp-pipeline-etvl/blob/main/src/custom_nlp/stage03_transform.py)
- [Analyze Stage](https://github.com/ajaneh/nlp-06-nlp-pipeline-etvl/blob/main/src/custom_nlp/stage04_analyze.py)

## Project Resources

- [Project Instructions](project-instructions.md)
- [Professional Python Guide](https://denisecase.github.io/pro-analytics-02/)
