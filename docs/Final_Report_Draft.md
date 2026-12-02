

## 3. Methods

### Data preparation

The cleaning script obtains the Cornell University arXiv metadata snapshot through Kaggle. It standardizes text, extracts submission dates using the first version date when available, removes duplicate paper identifiers, and excludes records missing essential information. It also excludes 2026 records. The main team-size and category analyses examine 1992–2025.

To manage dataset size, the script retains up to 1,000 papers per submission-year and primary-category combination using random seed 42. The saved notebooks report a cleaned dataset of 1,581,003 records spanning 1986–2025 before the main analysis date restriction. Because category groups are capped, this is a sampled dataset rather than a complete census of arXiv. All reported overall estimates describe the retained records.

### Team-size analysis

We estimate author counts by splitting author strings at commas and the word “and.” We calculate yearly mean and median author counts and compare the eight largest field groups between 1996–2010 and 2011–2025. The mean describes average authorship, while the median helps show whether changes are shared by typical papers or driven by very large teams.

The expanded topic-matching analysis includes all field groups with papers in both periods. It targets 1,000 papers total, allocating equal numbers from each period within each field and distributing the allocation as evenly as availability permits across fields. It uses random seed 42.

We embed titles and abstracts using `all-MiniLM-L6-v2`. Long texts are split into token chunks, their vectors are averaged, and the resulting paper vectors are normalized. Within each field, a one-to-one assignment maximizes total cosine similarity between earlier and recent papers. We retain the closest 60% of assigned pairs, rounded down, with at least one pair for small groups. Comparing author counts within these pairs examines whether team-size differences remain when the sampled papers have more similar text content. This procedure reduces some content differences but does not establish a causal effect of time.

### Category-based cross-field analysis

For each paper, we identify the distinct field groups represented by all its categories. A paper is cross-field if it includes more than one group. We calculate yearly percentages and examine field-level trends, excluding field-year groups with fewer than 100 papers from the filtered field comparison.

We also sample 3,000 papers, with 500 each from `cs`, `math`, `physics`, `astro-ph`, `hep-ph`, and `cond-mat`. We create 384-dimensional SBERT embeddings using chunked titles and abstracts, normalize them, and reduce them to 50 dimensions using PCA. We apply HDBSCAN and compare an initial configuration with a less restrictive configuration. Finally, we compare category-based cross-field percentages within the resulting semantic groups between 1992–2010 and 2011–2025.

### Author-history analysis

We process papers chronologically. Each author’s research profile consists of the field groups appearing in that author’s publications from earlier years. Profiles are updated only after all papers from the current year have been evaluated, preventing current-year publications from influencing their own comparisons.

A coauthor pair is comparable when both authors have known previous research fields. We classify the pair as cross-field when their prior field sets do not overlap. A paper qualifies as cross-field when it contains at least one such pair. We report both the percentage of comparable papers containing a cross-field pair and the percentage of comparable pairs that are cross-field. Authors are linked by normalized names rather than unique identifiers.

## 4. Results

### Team sizes across fields

The saved yearly table shows a mean of 7.13 authors per paper in 2025 and a median of three. The difference indicates that large teams influence the mean substantially.

All eight major field groups in the broad period comparison had higher mean author counts in 2011–2025 than in 1996–2010.

| Field group | Earlier mean | Recent mean | Change |
| --- | ---: | ---: | ---: |
| Astrophysics | 6.25 | 11.44 | +5.18 |
| Physics | 3.46 | 5.89 | +2.44 |
| Electrical engineering and systems science | 2.22 | 4.36 | +2.14 |
| Computer science | 2.63 | 3.81 | +1.18 |
| Condensed matter | 3.57 | 4.52 | +0.95 |
| Statistics | 2.50 | 3.22 | +0.73 |
| High-energy theory | 2.19 | 2.50 | +0.31 |
| Mathematics | 1.77 | 2.08 | +0.31 |

Changes are calculated before rounding, so displayed means may not subtract exactly to the displayed changes. Astrophysics had the largest increase among these groups, but its median remained four in both periods. This suggests that the increase was not evenly distributed across papers.

The expanded topic-matching findings table records the following changes. These figures remain provisional until the matching cells are rerun with saved outputs.

| Field | Matched pairs | Change in mean authors |
| --- | ---: | ---: |
| astro-ph | 16 | +3.81 |
| cond-mat | 16 | +0.81 |
| cs | 16 | +0.94 |
| eess | 13 | +1.46 |
| gr-qc | 16 | +0.69 |
| hep-ex | 16 | +152.44 |
| hep-lat | 16 | +2.94 |
| hep-ph | 16 | +0.69 |
| hep-th | 16 | −0.44 |
| math | 16 | −0.25 |
| math-ph | 15 | 0.00 |
| nlin | 15 | −0.53 |
| nucl-ex | 15 | +33.53 |
| nucl-th | 15 | −1.53 |
| physics | 15 | −5.00 |
| q-bio | 15 | +3.00 |
| q-fin | 15 | +0.73 |
| quant-ph | 15 | +0.60 |
| stat | 15 | +1.47 |

This table suggests that increases are not universal after topic matching. The very large changes in experimental high-energy and nuclear physics also show why small matched samples and extreme team sizes require caution.

### Category-based cross-field activity

The saved yearly results show that cross-field category listings did not increase steadily. Their share was 20.07% in 1992, reached 35.81% in 1995, and fluctuated afterward. More recently, it declined from 35.27% in 2020 to 31.22% in 2025, a decrease of approximately 4.05 percentage points. These figures describe the sampled records and should not be interpreted as population estimates for all science.

The semantic analysis produced two main clusters: one dominated by physics-related fields and another dominated by computer science and mathematics. The initial HDBSCAN configuration labeled 1,848 of 3,000 papers as noise. The less restrictive configuration reduced this to 1,467 papers while retaining two clusters.

Within each resulting group, category-based cross-field percentages were higher in the recent period.

| Semantic group | 1992–2010 | 2011–2025 |
| --- | ---: | ---: |
| Computer science–mathematics | 14.3% | 18.0% |
| Physics-related | 15.8% | 22.5% |
| Noise / unassigned | 19.4% | 32.3% |

These broad period comparisons can coexist with a decline after 2020. They summarize different time intervals and a different sample. The higher rate among unassigned papers suggests an association between cross-listing and difficulty assigning papers to dense clusters, but it does not establish why those papers were unassigned.

### Authors’ previous research fields

The author-history notebook examined 948,754 multi-author papers, of which 615,189 had at least one pair of authors with comparable previous histories.

| Measure | 2011 | 2025 |
| --- | ---: | ---: |
| Comparable papers | 16,239 | 52,130 |
| Papers containing a cross-field pair | 2,049 | 8,385 |
| Percentage of comparable papers | 12.62% | 16.08% |
| Percentage of comparable author pairs | 3.29% | 0.88% |

The paper-level rate rose by approximately 3.47 percentage points. However, the pair-level rate fell between these endpoints and fluctuated over the intervening years. Thus, more papers contained at least one pair with different prior fields, while such pairs represented a smaller share of all comparable pairs. Large teams contribute many pairs and can strongly influence this second measure.

## 5. Discussion

The findings provide different answers to the three project questions. First, average team size increased across the eight major field groups in the broad period comparison. However, stable medians in some fields and mixed provisional topic-matched results indicate that growth is not equally shared across papers or topics.

Second, category-based cross-field activity did not show a steady annual increase. The semantic sample showed higher cross-field percentages in the later broad period, while the yearly analysis showed a recent decline. The appropriate conclusion therefore depends on the period and sample being compared.

Third, papers increasingly included at least one coauthor pair with nonoverlapping prior research fields between 2011 and 2025. This supports an increase in one form of collaboration across backgrounds. The declining pair-level percentage prevents us from concluding that all measures of author-background diversity increased.

Several limitations make these answers incomplete. The year-category sampling cap changes the relative representation of fields and years, and we did not apply population weights. arXiv coverage also differs across fields and historical periods. Consequently, the results describe the sampled arXiv records rather than all scientific research.

Author information introduces additional uncertainty. Splitting names at punctuation can miscount authors, and the author-history notebook uses a different parser that primarily splits on commas. Shared names may merge different researchers, while spelling changes may split one researcher into several identities. Missing earlier publications also create incomplete profiles. Early years are especially affected because few histories have accumulated, so an initial rate near zero is not a reliable baseline for a long-term comparison.

The measures themselves are imperfect. Category cross-listing does not directly establish that authors have different backgrounds. Prior field sets describe observed publications rather than personal interests, and broad field groups have unequal levels of detail. Larger teams also have more opportunities to contain at least one cross-field pair.

The embedding analyses are exploratory. Topic matching uses small field-level samples, lacks a fixed minimum similarity threshold, and does not make paired papers identical in content. The clustering analysis leaves nearly half the sample unassigned even after tuning; its chunking also uses the nominal model limit without explicitly reserving space for special tokens, so boundary tokens may be truncated. Neither analysis reports confidence intervals or establishes causation.

With another semester, we would first improve author parsing and identity resolution, validate counts against structured author metadata, and rerun all notebooks against one documented dataset version. We would increase matched sample sizes, repeat sampling with several seeds, inspect matched papers manually, and add confidence intervals. We would also compare weighted and unweighted trends, test alternative category groupings, and analyze author-level topic embeddings using earlier publications only. Finally, we would examine whether the paper-level author-history trend remains after accounting for team size and field composition.

## 6. Conclusions

This project shows that collaboration has several dimensions that should be measured separately. Average authorship increased across major arXiv field groups, but the size of that increase varied substantially. Cross-field category listings fluctuated and declined in the most recent years examined. Meanwhile, a larger share of papers contained at least one coauthor pair with different observed prior fields, although the overall share of such pairs declined between the selected endpoints.

We therefore learn more by examining team size, paper content, and author histories together than by relying on a single collaboration measure. These distinctions are useful when interpreting claims that science is becoming more collaborative or interdisciplinary. Our results provide descriptive evidence about the sampled records and a foundation for more reliable comparisons with improved author identification, sampling, and uncertainty estimates.