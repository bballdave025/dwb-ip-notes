# IP Notes — JobSearchDS: The Wage–Security Puzzle

**Author:** David BLACK (DWB, GitHub @bballdave025)  
**Date recorded:** 2026-12-07  
**Status:** Future portfolio project — idea stage; parked, not an active implementation  
**Classification:** A (primary) — Independent Research. B (secondary) — Personal ML Learning Experiments. [Classification framework](IP_Classification_Framework_rev2026-06-08.md)

## 1. Motivating question: Which one is it?

Data science applied to a data scientist's own job search.

Two apparently opposing intuitions arose in a conversation about employment stability:

- Shorter employment relationships and the prospect of unemployment should tend to depress wages, since workers may accept less compensation to obtain or retain employment.
- Industry often offers higher salaries than academia, even though a tenured academic position can offer substantially greater employment security.

**Which one is it? Does employment insecurity push wages down, or must employers pay more to compensate for it?**

The working framing is a wage–security puzzle, or a tension between competing economic mechanisms, not a demonstrated logical paradox. An observed association across sectors is not the same as the causal effect of changing job security within an otherwise comparable position.

## 2. Competing mechanisms and testable hypotheses

- **Bargaining power:** Greater involuntary separation risk and poor outside options may reduce reservation wages and bargaining leverage.
- **Compensating wage differentials:** Workers with alternatives may require greater pay to accept less secure employment.
- **Voluntary mobility:** Short tenure may reflect opportunities for wage-increasing job changes rather than insecurity.
- **Human capital and labor demand:** Experience, firm-specific skills, productivity, occupation, sector, employer competition, and funding may affect both wages and tenure.

Separate wages offered before employment, wages during employment, and wages accepted after displacement. Distinguish an individual's response to a change in risk from cross-sectional differences between employers or sectors. The net effect may differ by population, labor-market conditions, and timing.

## 3. A related distributional hypothesis

The initial exploration moved beyond a remembered approximately five-year tenure statistic to the mean, median, and full tenure distribution. A possible second, smaller mode at longer durations was hypothesized, motivated in part by observing late-career job seekers who had separated before their intended retirement.

This observation from a local job-seeking group is a motivation, not representative evidence. Attendance and longer unemployment spells may both affect who is observed. The existence, location, and relative size of a second mode remain open questions; a mixture of populations need not be bimodal.

Distinguish:

- elapsed tenure among currently employed people (cross-sectional stock);
- completed and ongoing employment spells in a longitudinal cohort (flows and right-censoring);
- age at separation versus duration with an employer;
- voluntary resignation, involuntary separation, retirement, and other exits.

Retirement is not the primary separation event of interest. Treat it as a competing event, recognizing that forced or premature retirement may be difficult to identify. Do not silently treat labor-force withdrawal as successful reemployment.

Under stationary employment entry, finite positive mean spell length, and representative cross-sectional sampling of ongoing spells, the equilibrium elapsed-tenure density is proportional to the spell survival function:

$$
f_A(a)=\frac{S_T(a)}{\mathbb{E}[T]},\qquad S_T(a)=\Pr(T>a),\quad a\geq 0.
$$

Notation (time measured in years):

- $T$: nonnegative random variable for total employment-spell duration until any exit, including retirement, in this sampling identity.
- $A$: random variable for elapsed tenure in a currently ongoing spell, sampled at equilibrium.
- $a$: a particular elapsed-tenure value (years).
- $f_A(a)$: probability density of elapsed tenure at $a$ (inverse years).
- $S_T(a)$: survival function of total spell duration, i.e. the probability that the spell lasts longer than $a$ (dimensionless).
- $\Pr(\cdot)$: probability operator.
- $\mathbb{E}[\cdot]$: expectation operator (population mean); $\mathbb{E}[T]$ is mean total spell duration (years).

The density $f_A(a)$ is nonincreasing under these assumptions and can therefore obscure multimodality in completed spell durations. Cause-specific exit distributions require separate competing-risk analysis. Do not use current-tenure histograms or completed-spell-only averages as unbiased estimates of eventual job duration.

## 4. First experiment when resumed (small, reproducible MVP)

1. Retrieve and version official [BLS Employee Tenure](https://www.bls.gov/news.release/tenure.htm) tables, including a historical release available in 2023 ([2022 survey](https://www.bls.gov/news.release/archives/tenure_09222022.htm)). Record definitions, survey dates, populations, units, and weights.
2. Reproduce the reported median and plot the frequency and frequency density using actual bin widths. Mark open-ended bins explicitly. Estimate the arithmetic mean only with documented within-bin and tail assumptions; report sensitivity. Verify preliminary conversational calculations against original tables before publishing.
3. Build a synthetic demonstration showing how distinct spell-duration distributions, including a bimodal mixture, can yield similar elapsed-tenure distributions. Demonstrate the effects of length bias, right-censoring, and competing retirement events. Label all simulated data.
4. Construct a transparent salary–security model. With constant annual wage while employed, alternating employment and unemployment spells, and no earnings while unemployed, the renewal-reward baseline is

   $$
   \overline{Y}=w\frac{\mathbb{E}[T]}{\mathbb{E}[T]+\mathbb{E}[U]}.
   $$

   Notation and units:

   - $\overline{Y}$: long-run annualized earnings (USD/year).
   - $w$: constant annual wage while employed (USD/year).
   - $T$: random variable representing employment-spell duration (years), here in the alternating employment–unemployment model.
   - $U$: random variable representing the following unemployment-spell duration (years).
   - $\mathbb{E}[\cdot]$: expectation operator (population mean).
   - $\mathbb{E}[T]$: mean employment duration (years).
   - $\mathbb{E}[U]$: mean unemployment duration (years).
   - The ratio $\mathbb{E}[T]/(\mathbb{E}[T]+\mathbb{E}[U])$ is the long-run proportion of time employed (dimensionless).

   Assume a stable regenerative process with finite means and a positive mean cycle length. Compare secure and insecure positions across parameters, then optionally extend to benefits, wage growth, search costs, and risk aversion. This baseline does not model permanent labor-force exits or retirement.

Deliver one notebook and a short README with figures, reproducible source retrieval, assumptions, and limitations. A clean descriptive or simulation result is sufficient for the first portfolio release; do not require a causal result.

## 5. Optional empirical extension

Investigate [CPS public-use data](https://www.census.gov/programs-surveys/cps/data.html), the [BLS National Longitudinal Surveys](https://www.bls.gov/nls/), and the [Displaced Workers Survey](https://www.bls.gov/news.release/disp.htm). Establish which sources actually support linked spells, earnings, separation reasons, occupation, and age before selecting a cohort. Explore survey-weighted estimates, uncertainty, competing-risk cumulative incidence, and survival analysis where the design permits. Distinguish involuntary and voluntary mobility and compare pre- and post-separation wages when available. Study within comparable occupations and distinguish tenured academics from contingent academics. A regression or descriptive association is not a causal estimate; assess confounding, selection, and reverse causality before making stronger claims.

## 6. Provenance, scope, and IP boundaries

Conceived independently on personal time, December 7, 2026, during reflection on a job search and subsequent exploratory discussion with an AI assistant. This note records the motivating questions, working hypotheses, and proposed analytical workflow, not verified research results or a claim of novelty over established labor economics, survival analysis, or statistics. Review and cite prior literature before any substantive publication.

Use public or independently generated data only, with applicable source terms and provenance. Do not publish private networking conversations, identifiable job-seeker observations, personal correspondence, applicant records, or employer-confidential material. No employer-specific implementation is proposed. This note is subject to the repository's CC BY 4.0 license; source materials retain their own terms.

**Parking instruction:** Resume during an explicitly allocated portfolio-development block. This note is the deliverable for now; no data collection, code implementation, or new repository is required.

*End of document*
