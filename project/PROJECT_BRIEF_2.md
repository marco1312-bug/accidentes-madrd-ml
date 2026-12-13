# The end-to-end project: brief for the modelling notebook (lesson 09)

This document describes the **second deliverable of your end-to-end project**: the notebook
in which you turn the problem you framed in your project brief into a working model, what it
must contain, how you hand it in on lesson 09, and how it is assessed. It is handed out with
lesson 07, so that you build the notebook while the three lessons of block 3 teach each step.

The first deliverable ([docs/PROJECT_BRIEF.md](PROJECT_BRIEF.md)) framed the problem: a
dataset, a stakeholder, a decision, hypotheses, KPIs and an architecture. This one answers the
question that brief left open in its *Analytics / engine* layer: **can the data predict what
the stakeholder needs to know, well enough to change the decision?** The notebook is chapter 2
of your Assignment Brief (AB), and the model you save at the end is the one you deploy and
evaluate in block 4.

> **Same project, same dataset.** Start from your *corrected* brief, after the feedback. You may
> refine the target, a hypothesis or a KPI if the data forced you to, but say what changed and
> why in section 1 of the notebook. A new dataset at this stage needs the instructor's
> agreement first.

The unit this course belongs to is about **data supporting business processes**. A model with a
good score that nobody can act on does not meet that purpose; a modest model that measurably
improves on today's rule, explained so the stakeholder can trust it, does.

## 1. What you deliver, and when

|            |                                                                                                                                                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **What**   | One Jupyter notebook, `project-model.ipynb`, built from the template [resources/project-model-template.ipynb](../resources/project-model-template.ipynb), with the sections of section 3 below.                       |
| **Where**  | In **your own repository**, in the same `project/` folder as your `project-brief.md`.                                                                                                                                 |
| **How**    | Send the instructor the link to the notebook on GitHub before the deadline announced in class, through the same channel as the exercises (see [Communication and delivery](../README.md#communication-and-delivery)). |
| **When**   | Before lesson 09 (validation, tuning and interpretability). The exact date is announced in class.                                                                                                                     |
| **Who**    | Individual. You may discuss ideas with classmates, but the dataset, the modelling choices and the conclusions are yours.                                                                                              |
| **Length** | The Markdown cells together: 1,200 to 2,500 words. The code is not counted. Longer is not better.                                                                                                                     |

Nothing in this deliverable is autograded: the file name does not follow the
`lessonNN-…-exercises.ipynb` pattern, so the autograder skips it. The instructor runs it and
returns written feedback, which you incorporate before the notebook becomes chapter 2 of your AB.

### Technical requirements

The instructor will open your notebook, choose *Restart kernel and run all*, and read it. It must
survive that.

- **It runs top to bottom** on a fresh kernel, without errors, in under 10 minutes, with the
  course environment (`requirements.txt`). If you need an extra package, install it in the first
  code cell and say why.
- **The data loads without you.** Either commit the file under `project/data/` (CSV or Parquet,
  under 50 MB) or load it from a stable URL in the notebook. No absolute paths
  (`C:\Users\…`, `/home/…`): use paths relative to the notebook.
- **It is reproducible.** Fix `random_state` everywhere it exists, so two runs give the same
  numbers.
- **Outputs are saved.** Commit the notebook *after* running it, so the charts and tables are
  visible on GitHub without executing it.
- **Charts with plotly**, as in class, with a title and labelled axes, units included.
- **The final model is saved** with `joblib` as one scikit-learn pipeline (lesson 07,
  section 7), from raw columns to a prediction, to `project/model.joblib`. Block 4 serves it.
  Commit it if it is under 50 MB; otherwise say in the notebook how to rebuild it.

## 2. The ML task comes from the brief

Before writing any model code, translate your brief into an ML task. This is section 1 of the
notebook and the part most often got wrong: a model that answers a different question from the
stakeholder's decision is wasted work, however accurate it is.

| Question | Where it comes from | Example (bike sharing, from the first brief) |
|---|---|---|
| What decision does the prediction feed? | Brief §3.2 | Which stations to refill first each morning |
| Task type | The decision | Regression: how many bikes leave each station |
| Target: exact column or formula | Dataset card, candidate target | Departures per station and hour, next day |
| Grain: what is one prediction? | Brief §2, dataset card | One station × one hour |
| When is the prediction made, and for how far ahead? | The stakeholder's routine | At 6:00, for every hour of that day |
| Which features exist at that moment? | The architecture's refresh | Yesterday's counts, calendar, weather *forecast*, not observed weather |
| Today's rule (the baseline to beat) | How the decision is taken now | Same hour, same weekday last week |
| Model metric | The cost of errors | MAE in bikes, because the vans carry bikes |
| Business translation | KPIs, brief §3.4 | Fewer empty-station hours, van hours saved |

Classification, regression or both are accepted. Clustering alone is not enough for this
deliverable, because the brief committed you to a target you can predict, but you may add a
segmentation as an extra and use the segments as a feature.

**Leakage** is the commonest reason a model looks excellent and is useless: a feature that would
not be known at prediction time (the observed weather, a total that includes the target, a
status set after the outcome). List your features against the question *"would I have this
value at 6:00?"* before training.

## 3. What the notebook must contain

The template has one heading per section, with instructions and empty `# TODO` cells. Keep the
headings; delete the instructions as you replace them with your own text. Each section ends
with a short **What this means for the stakeholder** cell: two or three sentences in plain
language, no jargon. Those cells are what you will lift into the AB.

| § | Section | What it must show | Lesson |
|---|---|---|---|
| 0 | Executive summary | Five lines, written last: the question, the model, how much better it is than today's rule, what the stakeholder should do, the main limit | 12 (preview) |
| 1 | From the brief to an ML task | The table of section 2, filled in; what changed since the brief and why | 01, 07 |
| 2 | Data and quality | Loading, a short recap of the dataset card, the cleaning you applied and the numbers behind it (rows dropped, nulls filled, duplicates removed, outliers treated) | 02, 03 |
| 3 | What the exploration showed | The target's distribution, two to four charts that matter for the model, and a table with each hypothesis of the brief marked *supported*, *refuted* or *not testable yet*, with the evidence | 04, 06 |
| 4 | Features | The feature table: each engineered feature, how it is built and why it should help; the leakage check | 05 |
| 5 | Split and baseline | A split that respects time when your data has dates (train on the past, test on the future); today's rule and a naive baseline (mean, median or majority class), with their scores | 07 |
| 6 | Candidate models | At least **two** models besides the baselines, one simple (linear or logistic regression, a shallow tree) and one ensemble (random forest or gradient boosting), each as a pipeline; a comparison table on the validation data with the metrics that fit the task | 07, 08 |
| 7 | Metric and cost of errors | Why your main metric is the right one for this decision; for classification, the confusion matrix read in business terms and the threshold you chose; for regression, MAE against RMSE and where the large errors fall | 08 |
| 8 | Validation and tuning | Cross-validation (time-series splits when your data has dates), a grid or random search on the chosen model, and **one** final evaluation on the test set, which was not touched before | 09 |
| 9 | Interpretation | Feature importance (permutation importance, or SHAP if you want to go further); two or three individual predictions explained; whether the drivers match your hypotheses | 09 |
| 10 | Fairness, ethics and risks | Errors compared across at least one meaningful group (district, segment, period); personal or sensitive data involved and how it is protected; what goes wrong if the model is wrong, and for whom | 03 (legal & ethical), 09 |
| 11 | Recommendation | What the stakeholder should do with the model, the expected improvement over today's rule translated into a KPI or money, the conditions under which it should not be trusted, and what block 4 will add (deployment, monitoring) | 06, 12 |
| 12 | Saving the model | The final pipeline saved to `project/model.joblib`, reloaded and used for one prediction to prove it works; library versions printed | 07, 10 |
| 13 | References | Every source you used — the dataset, articles, documentation — in **APA** format | — |

Fit everything that is learned from data (scalers, encoders, imputers, the model) **on the
training data only**, inside the pipeline. Fitting a scaler on the whole table before the split
is leakage too.

## 4. How the notebook maps to the unit

The AB is assessed against the unit's Pearson criteria. This chapter is where you earn the
ones about building a data science solution; the brief and the deployment chapter earn the rest.

| Criterion | What it asks | Where you show it |
|---|---|---|
| P5 (LO3) | Discuss how data science tools and technologies support business processes | §1, §6: why these tools and this kind of model for this process |
| P6, P7 (LO4) | Design and implement a data science solution to support decision-making on a real-world problem | The whole notebook, running end to end |
| M3, M4 (LO3, LO4) | Evaluate the advantages of using data science to solve the problem and make justified recommendations | §5 to §8 against the baseline, §11 |
| D2 (LO4) | Evaluate the use of data science techniques against the organisation's business and user requirements | §7, §10, §11: the metric, its limits and the user's needs |
| D1 (LO2) | Evaluate the wider implications of using data to support processes in the organisation | §10 |

## 5. Self-check before you hand in

As with the brief, the notebook is graded on two dimensions, **technical** and **business**, and
both count the same.

| Criterion | Pass | Merit | Distinction |
|---|---|---|---|
| ML framing | Task type, target and metric stated and consistent with the brief | Grain, prediction moment and features available at that moment explicit; leakage checked | The metric is derived from the cost of errors in the stakeholder's process; changes from the brief justified |
| Data and features | Data loads, cleaning applied and reported with numbers | Features engineered with a stated reason; hypotheses of the brief revisited with evidence | Feature choices tested (with and without), dead ends reported honestly |
| Baseline and models | A baseline and two models trained and scored on held-out data | Split respects time; today's rule used as the baseline; comparison table with fitting metrics | Bias–variance trade-off discussed; the simplest adequate model preferred and justified |
| Validation and tuning | A cross-validation score reported | Cross-validation that matches the data; tuning with a search; one final test evaluation | Stability across folds discussed; overfitting diagnosed and addressed |
| Interpretation and ethics | Feature importance shown | Individual predictions explained; errors compared across one group | Fairness and privacy implications evaluated, with a mitigation for each risk |
| Recommendation | A recommendation is stated | The improvement over today's rule is quantified in the stakeholder's terms | Conditions of use, risks and next steps a manager could approve as they are |
| Reproducibility and communication | Runs top to bottom with saved outputs; sources cited | Seeds fixed, relative paths, model saved and reloaded; clear headings and charts | A stakeholder without a data background could follow every *What this means* cell; APA throughout |

## 6. What happens next

1. You receive written feedback on the notebook within the week after the deadline.
2. You correct it; its narrative, the *What this means for the stakeholder* cells and the key
   charts become chapter 2 of your AB.
3. In block 4 you deploy the model you saved (lesson 10), plan how to monitor it (lesson 11)
   and estimate its business impact for the final defense (lesson 12). Update the architecture
   diagram of your brief as the project grows.

Questions about the content of this brief go to class or to a GitHub Issue, so that the whole
group benefits. Anything personal goes by email, as listed in the README.
