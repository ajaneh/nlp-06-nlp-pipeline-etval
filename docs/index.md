# Module 6: Screening an arXiv Abstract with spaCy

## 1. Opening

**Alex Heyert | November 2026**

I wanted to see whether NLP could help me skim a scraped abstract for what
the paper studied, how the authors did it, and what they found. I saved
each part in a separate CSV field and made a word cloud for each one.

## 2. Data

I used the same arXiv paper as in Module 5, *Modern Earth-like Chemical
Disequilibrium Biosignatures Are Challenging To Constrain Through
Spectroscopic Retrievals*. I originally picked it because my master's
thesis advisor coauthored it. One CSV row represents one paper and holds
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

I changed the frequency chart from 20 bars to 10. I wanted to keep the
change simple and use the paper I had already picked for my custom
project. I expected `chemical` and `disequilibrium` to appear in the top
10 because both are central to the paper. `chemical` appeared six times,
and `disequilibrium` and `life` each appeared five times. Showing only ten
terms cut off several words with similar counts.

![Top 10 cleaned abstract tokens from the Phase 4 experiment](images/custom_top_tokens.png)

### Distilling the abstract

The example cleans and tokenizes the abstract and looks at the top N
tokens. This project includes that but expands on it by trying to distill
the abstract. I used spaCy to separate the abstract into sentences, then
used cue words and phrases to flag whether a sentence belonged to one of
three categories.

## 5. Methods and Settings

I used spaCy's `en_core_web_sm` model to find sentence boundaries in the
original abstract. The rules look for cues such as `goal`, `were used to`,
and `found that` anywhere in the abstract. A sentence can match more than
one role, and a field stays blank if there are no matches.

I tried removing some filler phrases after selecting the sentences. It
barely shortened the output, and the edits depended on the wording in
this abstract. I kept the original sentences in the CSV. For the word
clouds, I used the same settings for all three fields and filtered common
English stopwords. Word size reflects frequency within each cloud.

## 6. Verification

I checked that the saved arXiv page contained the title, authors, abstract,
subjects, and submission date. I ran the pipeline on that saved page and
checked that the CSV contained all three fields, both scientific findings,
and the low-noise condition for the transit result.

## 7. Results

### Research question

`research_question` captures whether chemical disequilibrium could be
detected for a modern Earth-like analog.

![Word cloud for the research question about detecting chemical disequilibrium](images/custom_research_question_wordcloud.png)

### Method

`method` captures the atmospheric retrievals, thermodynamics model, and
simulated transit observations.

![Word cloud for the retrieval, modeling, and simulation methods](images/custom_method_wordcloud.png)

### Main finding

`main_finding` captures both results. Disequilibrium was difficult to
detect in reflected light. The simulated transit case required very low
noise for tight constraints.

![Word cloud for the reflected-light and transit findings](images/custom_main_finding_wordcloud.png)

## 8. Observations

The transit sentence appeared in both the method and main finding fields
because it describes the simulation and reports what it showed. The main
finding field kept the qualifier "only at extremely low noise on the order
of several ppm."

## 9. Interpretation and Insights

I could separate what the paper studied, how the authors did it, and what
they found. A word cloud for each part gives me a quick overview without
crowding all three into one plot. For example, the finding cloud draws my
eye to noise, and the original sentence explains how low it needed to be.

## 10. Limitations

I only used one abstract, so my choice of cue words may be biased toward
how this paper was written. The three extracts are still a bit long, and
the clouds lose word order, which can make phrases such as `Gibbs free
energy` harder to recognize. The transit sentence also contributes words
to both the method and finding clouds.

## 11. Next Steps

I would refine the three roles to keep just the keywords and phrases that
carry the most meaning, such as a measurement technique or a condition
on a finding. I would compare those phrases with the original sentences
and try the same approach on another abstract.

## Project Links

- [Project repository](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval)
- [Processed CSV and visualizations](https://github.com/ajaneh/nlp-06-nlp-pipeline-etval/tree/main/data/processed)
- [Example project](https://github.com/denisecase/nlp-06-nlp-pipeline)
- [Data source on arXiv](https://arxiv.org/abs/2505.16231)
- [Module instructions](project-instructions.md)
