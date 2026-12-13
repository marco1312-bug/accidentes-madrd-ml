# The end-to-end project: brief for model selection, evaluation and deployment (lesson 10)

This document describes the **third deliverable of your end-to-end project**. It has two parts:

- **Part A: model selection, evaluation and interpretation.** A notebook that puts the model of
  deliverable 2 through the questions a stakeholder should ask before trusting it: was the best
  family chosen, by a fair search, with an honest estimate of its error? Where does it fail, and
  why does it predict what it predicts?
- **Part B: deployment.** The model chosen in part A, put in the hands of the person who takes the
  decision: a batch job, plus an API or an app, safe and at a known cost.

It is handed out with lesson 10 (model deployment) and handed in after it. Lessons 08 and 09 are the
worked examples for part A; lesson 10's notebook is the worked example for part B.

The first deliverable ([L01_PROJECT.md](L01_PROJECT.md)) framed the problem. The second
([L02_PROJECT.md](L02_PROJECT.md)) answered *can the data predict it?* and ended with
`project/model.joblib`. This one answers **which model, how sure are we, why does it say what it
says, and how does its answer reach the stakeholder?** Together, the two parts are chapter 3 of your
Assignment Brief (AB).

> **Same project, same data.** Start from your *corrected* notebook, after the feedback on deliverable
> 2, and from the settings of your lesson 09 workout. A new dataset at this stage needs the
> instructor's agreement first.

A model that wins on one validation split, that nobody can explain, and that only runs in a notebook
supports no business process. A model chosen fairly, measured honestly, explained in the
stakeholder's words and served when they decide, does.

## 1. What you deliver, and when

| | |
|---|---|
| **What** | **Part A**: `project/project-evaluation.ipynb`, built from [resources/project-evaluation-template.ipynb](../resources/project-evaluation-template.ipynb), with the sections of section 3. **Part B**: a `project/deploy/` folder built from [resources/project-deploy-template/](../resources/project-deploy-template/), whose `README.md` is your **deployment report**, with the sections of section 4. |
| **Where** | In **your own repository**, next to `project-brief.md` and `project-model.ipynb`. |
| **How** | Send the instructor **two links** on GitHub, the notebook and the `project/deploy/` folder, before the deadline announced in class, through the same channel as the exercises (see [Communication and delivery](../README.md#communication-and-delivery)). |
| **When** | After lesson 10 (model deployment). The exact date is announced in class. |
| **Who** | Individual. You may discuss ideas with classmates, but the choices, the code and the conclusions are yours. |
| **Length** | Part A: the Markdown cells together, 1,000 to 2,000 words. Part B: the report, 800 to 1,500 words. Code blocks and tables are not counted. Longer is not better. |

Nothing in this deliverable is autograded. The instructor runs the notebook, clones your repository,
runs the commands of your report, reads both and returns written feedback, which you incorporate
before they become chapter 3 of your AB.

### What the folder contains

```
project/
├── project-model.ipynb        deliverable 2
├── project-evaluation.ipynb   part A: selection, evaluation, interpretation; saves the two files below
├── model.joblib               the chosen pipeline (replaces deliverable 2's): stays here, never copied
├── data/                      your data, as in deliverable 2
└── deploy/                    part B
    ├── README.md              the deployment report
    ├── model_card.json        written by project-evaluation.ipynb §6
    ├── serving.py             the contract + the one function every route calls + the batch job
    ├── api.py                 the REST API          (at least one of api.py and app.py)
    ├── app.py                 the Streamlit page
    ├── lookup.parquet         only if some inputs are looked up (section 4.1)
    ├── sample_requests.csv    ten to twenty requests, for the proof
    └── app.png                a screenshot of the app, if you built it
```

### Technical requirements

- **Both run with the course environment** (`requirements.txt`: it already has scikit-learn, scipy,
  `fastapi`, `uvicorn`, `streamlit`, `joblib` and `httpx`). An extra package (SHAP, for example) is
  installed in the first cell of the notebook or listed in a `requirements.txt` inside
  `project/deploy/`, with a line saying why.
- **The notebook runs top to bottom** on a fresh kernel, without errors, in under 15 minutes. If your
  table is large, search fewer combinations or explore on a sample, and say so. It is committed **with its
  outputs**.
- **Reproducible.** `random_state` fixed everywhere (the template's `RANDOM_STATE`); the model card
  records the library versions; `serving.py` warns when they differ.
- **The test set is used once**, in §4 of the notebook, after every choice is made. Choosing the family,
  the settings or the threshold by looking at the test score is the mistake this deliverable checks
  first.
- **The batch job is required**, plus **at least one** of the API and the app, and every route gives
  exactly the notebook's prediction for the same request.
- **No secrets in the repository** (the API key comes from an environment variable) and **no absolute
  paths** (`C:\Users\…`, `/home/…`).
- **Charts with plotly**, with a title and labelled axes, units included.

## 2. Part A starts where deliverable 2 stopped

Deliverable 2 trained a simple model and an ensemble and tuned one of them. Part A asks the
questions that tell a lucky model from a good one:

| Deliverable 2 did | Part A asks |
|---|---|
| Two models, one tuned | Every family gets its own search: is the winner better than the *best* version of the others? |
| One search method | Grid, random and successive-halving search on the same budget: which finds good settings for the least work? |
| The best cross-validated score | Is the win larger than the noise between folds (one-standard-error rule)? How optimistic is a tuned score (nested cross-validation)? |
| A score | Bias or variance: would more data help, or a simpler or richer model (learning and validation curves)? |
| A default threshold or none | Which threshold, chosen on validation data by the cost of each mistake? Are the probabilities calibrated? For regression: where do the large errors fall? |
| Feature importance | In which direction does each driver move the prediction (partial dependence, ICE)? Why did the model get one case badly wrong? |

The template gives you a **structure and ideas, not a recipe**: the settings, three candidate
pipelines to adapt, one heading per section with what to answer, and commented hints of the tools
you could use. Reuse your deliverable 2 code for loading, cleaning, features and the split. Pick the
ideas that fit your problem; the lesson 08 and 09 notebooks and your lesson 09 workout are the
worked examples.

## 3. What the notebook (part A) must contain

Keep the template's headings. Every section ends with a **What this means for the stakeholder**
cell: two or three sentences in plain language, with the numbers. Those cells are what you lift into
the AB.

| § | Section | What it must show | Ideas from the template | Lesson |
|---|---|---|---|---|
| — | Setup | Your settings and the candidate pipelines, adapted | three families, simplest first; time-aware folds | 07 |
| 1 | Starting point | Data and split as in deliverable 2; the scores of today's rule, a naive baseline and your deliverable 2 model on validation data | — | 07 |
| 2 | Model selection | At least **three** families tuned on the same folds, in one table with mean and spread; **two search strategies** compared on one family; the family you keep and why | `GridSearchCV` vs `RandomizedSearchCV` on one budget; `HalvingRandomSearchCV`; the simplest family within the spread | 08, 09 |
| 3 | Evaluation | How good the model really is, and where it goes wrong, with the checks that matter for your problem | scores per fold; nested CV; learning and validation curves; threshold by cost, calibration; error by size of the prediction | 08, 09 |
| 4 | One test evaluation | The chosen model against today's rule and your deliverable 2 model, **once**; compared with the cross-validated estimate | — | 07, 09 |
| 5 | Interpretation | Which features matter, in which direction, why the model got a case wrong, who it fails; whether the drivers match your hypotheses | permutation importance; partial dependence and ICE; errors per group; SHAP (optional) | 09, 03 (ethics) |
| 6 | Save the model | `model.joblib` and `deploy/model_card.json` written, reloaded and checked | a filled-in example cell | 10 |
| 7 | References | Every source, in **APA** format | — | — |

Section 0, the executive summary, is written last: the model, how much better than today's rule,
how sure you are, what drives it, and when not to trust it.

## 4. The deployment (part B)

### 4.1 The serving contract comes from the decision

Before writing any serving code, decide **who asks, when, and with what**.

| Question | Where it comes from | Example (bike sharing, from the first two briefs) |
|---|---|---|
| Who uses the prediction? | Brief §3.1 | The operations supervisor |
| When is it needed? | Notebook, prediction moment | Every day at 6:00, for every station and hour |
| Which route fits that moment? | Lesson 10 §5–§7 | **Batch**: one scheduled run at 5:30 writes the day's list |
| Does anyone need answers in between? | The stakeholder's routine | Yes: the van drivers re-check a station during the day → **app** on a phone |
| What does the caller know? | The contract | Station and hour; the rain forecast |
| What must be looked up? | Inputs the caller cannot compute | Yesterday's departures, the 4-week average: `lookup.parquet`, refreshed nightly |
| What is the answer, in their words? | Part A §3, §4 | *Bikes to bring*, rounded up, never negative |
| What is refused? | Validation | An unknown station, an hour outside 0–23, a missing forecast |

**Start with batch.** It is the cheapest route, the easiest to audit (every run leaves a file) and it
covers most business decisions, which are taken on a schedule. Add the API when another system needs
answers between runs; add the app when people do.

In the template, the only code you edit is the SETTINGS block at the top of `deploy/serving.py` (the
task, the request fields, allowed values, lookup keys, the answer's name). `api.py` and `app.py` build
their validation and their widgets from it, and the threshold and positive class come from the model
card. If some inputs cannot come from the caller, save their latest values, one row per key and
computed by the same code as training, to `deploy/lookup.parquet` from your notebook.

**Leakage at serving time** is the deliverable 2 mistake met again: a model input nobody can supply at
the moment of the request. The honest fix is in the notebook (drop or lag the feature, rerun part A),
not a guess in `serving.py`.

### 4.2 What the report must contain

The template's `README.md` has one heading per section, with instructions in block quotes.

| § | Section | What it must show | Lesson |
|---|---|---|---|
| 0 | Summary | Five lines, written last: who uses the model, through which route, how often, what it costs to run, the main limit | 12 (preview) |
| 1 | Who uses it, when, and through which route | The stakeholder, the moment of the decision, the route(s) chosen and why the others were not | 01, 10 |
| 2 | The serving contract | Every model input with its source at prediction time (caller, lookup, computed) and why it is known then; the request and the answer written out | 07, 10 |
| 3 | Files and how to run them | What each file does; the exact commands for batch and for the API and/or the app | 10 |
| 4 | Proof that it works | The batch output (and the API's) equal to the notebook's predictions for `sample_requests.csv`; five wrong requests and the API's refusal for each (401, 422); a screenshot of the app | 10 |
| 5 | Security and data protection | The risk table of lesson 10 §8.1 for *your* deployment, plus personal data, who may call the service, what the logs keep; the regulation that applies (GDPR, sector rules) and where the data must stay | 03, 10 |
| 6 | Cloud and cost | One provider and service per route; a monthly estimate from the provider's pricing calculator with its assumptions (calls per day, minutes per run, memory, region); at least two providers compared | 10 |
| 7 | The architecture, updated | The diagram of your brief, redrawn with what now exists; real and planned parts marked | 01, 10 |
| 8 | Limits and what the stakeholder should know | When the answer must not be trusted (take it from part A §3 and §5), what happens if the service is down, what lesson 11 will have to monitor | 09, 11 (preview) |
| 9 | References | Every source you used, in **APA** format: the dataset, documentation, pricing pages | — |

Running it in a real cloud is **not** required; an estimate from the pricing calculator is. If you do
deploy it (Streamlit Community Cloud, Render, Hugging Face Spaces, a cloud free tier), give the URL in
§6, keep the key in the platform's secret settings, and make sure nothing personal is exposed.

## 5. How the deliverable maps to the unit

| Criterion | What it asks | Where you show it |
|---|---|---|
| P4 (LO2) | Describe common threats to data and how they can be mitigated at a personal and organisational level | B §5: the risks of *your* service and what the code and the platform do about each |
| P5 (LO3) | Discuss how data science tools and technologies support business processes | A §2: search methods compared; B §1, §6: routes and cloud services for this process |
| P6, P7 (LO4) | Design and implement a data science solution to support decision-making on a real-world problem | A §2–§4: the selection and its evaluation; B §2–§4: the running service |
| M3 (LO3) | Evaluate the advantages of using data science to solve the problem | A §4: the gain over today's rule, honestly estimated; B §6: at what cost |
| M4 (LO4) | Make justified recommendations that support decision-making | A §2, §3: the family and the threshold chosen, with their reason; A §0 |
| D1 (LO2) | Evaluate the wider implications of using data to support processes in the organisation | A §5, B §5, §8: who the errors fall on, privacy, regulation, failure |
| D2 (LO4) | Evaluate the use of data science techniques against the organisation's business and user requirements | A §3, §5: threshold by business cost, explanations the user accepts; B §1, §2: the route matched to the user's routine |

## 6. Self-check before you hand in

As with the brief and the notebook, the deliverable is graded on two dimensions, **technical** and
**business**, and both count the same.

| Criterion | Pass | Merit | Distinction |
|---|---|---|---|
| Model selection | Three families tuned on the same folds and compared | Grid, random and halving compared on one budget; the choice follows the one-standard-error rule or departs from it with a reason | Nested CV reported and the quoted estimate justified; bias–variance read from the curves and acted upon |
| Evaluation | One test evaluation against today's rule | Threshold (or error range) chosen on out-of-fold data; errors per group | Threshold set by the cost of each mistake; calibration checked; test, CV and nested estimates reconciled |
| Interpretation | Permutation importance shown | Partial dependence/ICE read in direction and shape; worst and typical cases explained | Drivers confronted with the brief's hypotheses; a driver the stakeholder would reject, or that may be missing at prediction time, identified and handled |
| Deployment | Batch job and one on-demand route run from the README's commands | All routes share `serving.predict()` and equal the notebook's answers; invalid requests refused with a readable message | API **and** app, or the app calls the API; leakage at serving time checked |
| Security, cloud and cost | API key read from the environment; a provider named per route | Risk table for this project; monthly estimate with assumptions | Personal data and regulation evaluated with mitigations; two providers compared, cost set against the value of the decision |
| Communication | Both run with saved outputs; headings kept; APA | Every ✍️ cell answered with numbers; architecture diagram updated | A stakeholder without a data background could follow the summary and run the app; limits a manager could approve as they are |

## 7. What happens next

1. You receive written feedback within the week after the deadline.
2. You correct both parts; they become chapter 3 of your AB.
3. Lesson 11 (monitoring and MLOps) starts from the service you built: what to watch once it runs,
   when to retrain, how the model is versioned. The error range and the worst-served group of part A
   (§3, §5) are the first things to monitor.
4. Lesson 12 turns the whole project into the business case and the 10-minute final defense: the gain
   over today's rule (part A §4) and the running cost (part B §6) are the two sides of the ROI.

Questions about the content of this brief go to class or to a GitHub Issue, so that the whole group
benefits. Anything personal goes by email, as listed in the README.
