# Lab session #4: Towards reproducing and replicating results (REP 2026-2027)

*Update: due to canceling of some sessions, the instructions (including deliverables) have been edited. The spirit remains: having fun and learning, re-visiting an hopefully interesting contribution, reproducing as much as you can the original results, findings, and conclusions, and exploring possible replications. Contrary to previous years, we will only design replications (though "small" replications can be of course done, but are optional).
I recommend to spend 6 hours of lab sessions for the reproduction, and the replication effort/design in 2 hours of lab sessions (of course, extra-work might be needed outside the pure lab sessions)*

You have chosen one paper (see the [README](README.md) or you have discussed with me the inclusion of another paper). The goal now is to:

1. **reproduce** some results of the original paper (including difficulties/obstacles of this reproduction endeavour)
2. **define a protocol** for a variation of the original study (replication): what to vary
   and how, the hypothesis, and the expected results.

**AI usage:**

* **Steps 1 and 2 are AI-free**: read and analyze the paper yourselves, and answer the
  questions in your own words, without asking an AI to read, summarize or explain it. The
  goal is that *you* understand the paper.
* **From Step 3 on, you can be *assisted* by AI** (e.g. to set up the environment, write
  scripts). But you remain responsible for what is produced: understand and check it end
  to end, and be able to review and explain any step (any command, line of code or
  configuration). In particular, **don't use AI to write your report and to interpret results: explain in your own words**.
  Declare the usage in your README: tool, model, what for, and what you
  checked.
  
## (Step 1) Read and analyze the paper (AI-free)

Understand the context, domain and scope first: read the abstract, introduction and conclusion to
get the objectives, hypotheses, methods and key findings. Review the related work the
authors cite... If references seem/are missing, search for them (e.g. Google Scholar,
https://scholar.google.fr/) with the key terms of the paper.

**Questions to check your understanding** (they help you verify that you "get" the
paper; they are not an exam: answer them briefly, in your own words):

* What is the *main* research question or hypothesis? Why is it significant in its field?
* Which "gap" in existing knowledge/related work does it address? Which prior work does it build upon or
  differ from?
* What are the primary objectives of the paper? Are there secondary or exploratory questions?
* What are the key results?

## (Step 2) Identify what reproducibility and replicability require (AI-free)

* **Data**: are the datasets available and accessible? It includes pre-processing steps,
  transformations and selection criteria.
* **Methods and code**: experimental setup, selected/implemented algorithms, statistical analyses, software
  versions, linked code repositories, dependencies and environment requirements...
* **Results and metrics**: how results are measured and reported: key metrics, thresholds (if any) and statistical tests.
* A reproducibility statement or checklist (appendix, supplementary material) may exist.
  Note any missing data/component (such as: proprietary code, inaccessible data).

**Questions to check your understanding** (they help you verify that you "get" the
paper, in your own words):

* Which data, source code/software (including tools, libraries and environments, etc.), or inputs are required? Are they openly available? If not, whatis the *impact* on the reproducibility effort?
* More specifically, which methods and algorithms are used/described? Is it standard or custom? Are parameter settings (if it makes sense) given?
* Which material resources are needed to reproduce the results (e.g. GPU, computing time,
  storage, API credits for commercial models, paid or restricted-access data)? Do you have
  access to them? If not, which subset of the results can you realistically reproduce?
  **Report this ASAP and discuss it with me**, do not wait for the end of the work.

**List** every possible variability of experiments: ambiguity or vague description (unclear method or parameter), and every
potential factor (random seeds, data randomness, subjective decisions in data
processing or analysis) that can vary the results.

## (Step 3) Reproduce

Now you more or less "get" the paper, your goal is to obtain the original results as closely as possible, with the same data, methods and
analyses, using the original code and data when available. 

* **Data**: get the original datasets (repository or authors)... check that format and
  contents match the paper. Re-apply exactly the same pre-processing (as documented or as shared in the mentioned repo/reproduction material).
* **Computational environment**: set up the environment of the study (languages, libraries, versions).
  If unspecified, choose versions consistent with the date of the study and *record your
  choices* (note: it can be a variability factor worth exploring in the replication). Use *Docker and automated scripts* for a reproducible environment. Note environment settings, random seeds and hardware requirements that may influence the
  output (note: it can be useful for the replication effort).
* **Compare** your results with the paper, focusing on the key metrics and statistical
  results supporting the main claims.
* **Document deviations**: are they random, or linked to the environment, or missing
  parameters, or other variations? Also describe the challenges you faced (unclear code,
  undocumented parameters, data inconsistencies) and how you overcome them.

Advice: ideally, reproducing a study involves reproducing all original experiments. But it can be highly costly (from a computational point of view) and/or requires significant engineering effort. Hence a strategy is to reduce the dimensionality of the experimental space and only consider a subset/sample of experiments, hopefully representative and of high quality. 
In general, it is a good approach to first operate over a sample, and then iterate until covering all experiments. 
For this work, I advice to follow this approach since we're limited in time. In a nutshell, start with a small subset of the experiments, reproduce, get results, check findings, and iterate. 

**Conclude: is it reproducible?** In a nutshell, do you confirm the original results, to what degree, and
which factors explain the differences?

## (Step 4) Design the replication protocol

The goal here is to test robustness and generalizability of the original study by introducing controlled variations and
checking whether the findings still hold. 

Sources of variability to examine:

* *Data sensitivity*: do findings depend on dataset size, distribution, feature types?
  Would other datasets generalize?
* *Methodological adjustments*: model parameters, feature selection, random seeds…
* *Environment*: hardware, software, library dependencies.

Threats to replicability, examples: **randomness** (set or vary seeds), **sampling bias** (vary
sample groups), **parameter sensitivity** (vary parameter values).

**This year, it is highly recommended to reuse all observations and effort made during reproduction (step 3). That is, throughout your reading, understanding, and reproduction effort, you have certainly noticed some details worth revisiting or "discussable" or simply limits acknowledged (or not) in the original study**

*Modelling all possible variations:*
* the variability factors (features);
* for each feature, its possible values (e.g. True/False), and why it is worth considering;
* the logical constraints across factors.
=> elaborate a feature model in UVL leveraging the UVL-studio (as in lab session 3)

**Formulate a hypothesis for each variation**, for example *"The original results are robust to
parameter variations in model X settings."* State the expected results and the limits of
deviation that would indicate some "fragility" of the original findings/results.

## Deliverables (end of session)

* short answers to the questions of Steps 1 and 2 (including the resources needed), and the lists of ambiguities and variability
  factors
* the reproduction: Docker setup and scripts, reproduced results compared with the
  paper, documented deviations and challenges, and your conclusion on reproducibility;
* the replication protocol: variability factors (values, rationale, constraints, feature model),
  hypotheses and expected results;
* the AI usage statement in your README.

The deliverables will be through a git. 
There is a template (see tp4-template.md) to fill!

Deadline: 18 december 2026
