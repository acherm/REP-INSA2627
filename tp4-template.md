# Lab session #4: README template (REP 2026-2027)

The deliverable of [lab session #4](tp4-reproduce-replicate-2627.md) is a *git repository* with
code, data and any artefact needed to reproduce the results and to support your
replication protocol. There is also a `README.md` (see below) to put in the git.

Copy the template below into your `README.md` and fill it in. 
Replace the text in italics, keep the ((sub)-sub)sections' names.
You can well restructure the README.md but try to stick to this template. 

----

# Project title

*Group members.*
*Paper: full reference and link.*

## Introduction

*Briefly introduce the subject of the study, the problem it addresses, and the key results or
insights you obtained from the reproduction effort and the design of the replication.*

## What the study is about

*Steps 1 and 2 of the instructions: AI-free, short answers, in your own words.*

### Research question and results

- **Main research question or hypothesis, and why it is significant:** *...*
- **Gap addressed and prior work it builds upon or differs from:** *...*
- **Primary objectives, and secondary or exploratory questions (if any):** *...*
- **Key results:** *...*

### What reproducing requires

- **Data, source code, software and inputs:** *what is required, whether it is openly
  available, and the impact on the reproduction when it is not.*
- **Methods and algorithms:** *standard or custom, and whether parameter settings are given.*
- **Material resources:** *GPU, computing time, storage, API credits, restricted data... what
  you have access to, and which subset of the results you can realistically reproduce.*

### Ambiguities and variability factors

*List every ambiguity or vague description you found in the paper and its material, and every
factor that can potentially vary the results.*

## Reproducibility

### How to reproduce the results

1. **Requirements**
   - *List dependencies and their versions, and any system or hardware requirement.*
   - *Record the choices you made when the paper does not specify a version or a setting.*

2. **Setting up the environment**
   - *Instructions to build and run the Docker image:*
     ```bash
     docker build -t reproducible-project .
     docker run -it reproducible-project
     ```

3. **Reproducing the results**
   - *How to run the automated scripts that produce the data, and the scripts or notebooks
     that analyze it:*
     ```bash
     bash scripts/run_analysis.sh
     ```
   - *Expected running time, and where the outputs are written.*

4. **Automation (bonus)**
   - *The GitHub Action that produces and/or analyzes the data automatically.*

### Reproduced results

*Compare your results with the paper, focusing on the key metrics and statistical results
that support the main claims (comparison tables, plots). You should also comment tables/plots!*

| Result (table/figure of the paper) | Original | Reproduced | Comment |
|------------------------------------|----------|------------|---------|
| *...*                              | *...*    | *...*      | *...*   |

### Deviations and challenges

- *Report any deviation from the original study, and its possible cause (randomness,
  environment, missing parameter, other variation).*
- *Describe the challenges you faced (unclear code, undocumented parameters, data
  inconsistencies...) and how you overcame them, including what you improved (if any).*

### Is the original study reproducible?

*Do you confirm the original results, to what degree, and which factors explain the
differences? Support your answer with the evidence above.*

## Replication protocol

*This year the replication is designed, not necessarily executed. Mainly reuse what you observed
during the reproduction, but feel free to be "out of the box".*

### Variability factors

| Variability factor | Possible values | Why it is worth considering |
|--------------------|-----------------|-----------------------------|
| *...*              | *...*           | *...*                       |

**Constraints across factors:** *document the logical constraints or interdependencies
among variability factors (if any).*

### Feature model of the replication

*The feature model in UVL (made with UVL Studio, as in lab session #3): link to the `.uvl`
file of your repository, a picture of the diagram, and the number of valid configurations.*

### Hypotheses and expected results

*One hypothesis per variation: what you expect, and the limit of deviation that would
indicate some fragility of the original findings.*

| Variation | Hypothesis | Expected result | Deviation indicating fragility |
|-----------|------------|-----------------|--------------------------------|
| *...*     | *...*      | *...*           | *...*                          |

### Replication executed (optional)

*If you ran a small replication: instructions to execute it, presentation and analysis of
the results, and whether it confirms the results and conclusions of the original study.*

## Conclusion

- *Recap your findings on reproducibility and on the replication protocol.*
- *Discuss the limitations of your work, and what should be done next.*

## AI usage statement

*Steps 1 and 2 are AI-free. From Step 3 on, declare each usage.*

| Tool and model | Used for | What you checked |
|----------------|----------|------------------|
| *...*          | *...*    | *...*            |
