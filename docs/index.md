# Module 6: Screening an arXiv Abstract with spaCy

## 1. Opening

**Alex Heyert | November 2026**

This project uses spaCy and cue words to extract the research question,
method, and main finding from an arXiv abstract. The pipeline saves each
role in a separate CSV field and generates a word cloud for each field.

## 2. Data

I used the same arXiv paper as in Module 5, *Modern Earth-like Chemical
Disequilibrium Biosignatures Are Challenging To Constrain Through
Spectroscopic Retrievals*. I chose this paper because my master's
thesis advisor coauthored it. One CSV row represents one paper and contains
its metadata, abstract, and derived fields. [Source abstract](https://arxiv.org/abs/2505.16231)

## 3. Techniques Applied

- **Requests and Beautiful Soup** retrieve the page, check for the expected
  HTML elements, and extract the metadata and abstract.
- **spaCy** tokenizes the abstract for the frequency chart and separates
  the original abstract into sentences for the three role fields.
- **Pandas, Matplotlib, and WordCloud** store the results in a CSV and
  generate the visualizations.

## 4. Custom Modifications

### Phase 4 small technical change

I reduced the chart from 20 bars to 10 and ran the pipeline on the
Module 5 paper. I expected `chemical` and `disequilibrium` in
the top 10. `chemical` appeared six times, and `disequilibrium` and
`life` each appeared five times. The cutoff left out words with similar
counts.

![Top 10 cleaned abstract tokens from the Phase 4 experiment](images/custom_top_tokens.png)

### Distilling the abstract

The custom pipeline extends the example's token frequency analysis.
spaCy splits the abstract into sentences, and cue phrases identify
candidate sentences for each role.

## 5. Methods and Settings

The pipeline uses `en_core_web_sm` to segment the original abstract.
Rules search for cues such as `goal`, `were used to`, and `found that`.
A sentence can match multiple roles. Fields without matches remain blank.

Removing filler phrases produced only a small reduction in length, so
the CSV retains the original sentences. The word clouds include bigrams.

## 6. Verification

I ran the pipeline on saved arXiv HTML and checked that validation found
the title, authors, abstract, subjects, and submission date. I also checked
that the three CSV fields contained sentences from the original abstract.

## 7. Results

First sentence of each field, pulled from
[`custom_processed.csv`](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/blob/main/data/processed/custom_processed.csv).

### Abstract Research question

> The main goal of this study was to explore the detectability of chemical disequilibrium for a modern Earth-like analog.

![Research question word cloud](images/custom_research_question_wordcloud.png)

### Abstract Method

> Atmospheric retrievals coupled to a thermodynamics model were used to determine posterior distributions for the available Gibbs free energy given simulated observations at various noise levels.

![Method word cloud](images/custom_method_wordcloud.png)

### Abstract Main finding

> In reflected light, chemical disequilibrium signals were difficult to detect and limited by the constraints on the CH4 abundance, which was challenging to constrain for a modern Earth case with simulated observations spanning ultraviolet through near-infrared wavelengths with V-band SNRs of 10, 20, and 40.

![Main finding word cloud](images/custom_main_finding_wordcloud.png)

## 8. Observations Interpretation and Insights

For this abstract, cue phrases were sufficient to identify the research question, method, and main finding. The three word clouds provide an overview of the vocabulary in each field. The CSV preserves the full sentences for context.
I was able to identify the sentences for all three roles, the roles appear to match their designation. The extracted fields are a bit lengthy. While they do split up the abstract, they don't concisely summarize each part. This is due in part to the length of the sentences.

## 10. Limitations

The cue words may reflect the phrasing of the single abstract used in
the analysis. Their performance on other abstracts remains untested.
The word clouds omit sentence order.

## 11. Next Steps

Extract keywords and phrases for each role and evaluate the approach on
a second abstract.

## Project Links

- [Project repository](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval)
- [Processed CSV and visualizations](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/tree/main/data/processed)
- [Example project](https://github.com/denisecase/nlp-06-nlp-pipeline)
- [Data source on arXiv](https://arxiv.org/abs/2505.16231)
- [Module instructions](project-instructions.md)
