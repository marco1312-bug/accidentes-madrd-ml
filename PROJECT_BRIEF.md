# The end-to-end project: brief for the dashboard session (session 7)

This document describes the **first deliverable of your end-to-end project**: what you hand
in on the dashboard session (session 7 of the calendar), in which format, and how it is
assessed. It is handed out during the lesson 04 sessions so that you have two weeks to
choose a dataset and frame your problem before the dashboard day.

The project is **individual** and it is the backbone of your Assignment Brief (AB): each
block of the course adds a chapter, you receive feedback on each one, and the corrected
chapters become the final report and the 10-minute defense of the last day. This brief is
the first chapter.

> **One dataset for the whole course.** The dataset you choose here is the one you will clean
> (block 1 techniques), explore and dashboard (block 2), model (block 3) and deploy and
> evaluate (block 4). Choose it with the whole project in mind, not only the dashboard.

## 1. What you deliver, and when

| | |
|---|---|
| **What** | One Markdown file, `project-brief.md`, with the five parts of section 2 to 5 below, plus the architecture diagram. |
| **Length** | 800 to 1,500 words, plus the diagram and the dataset card. Longer is not better. |
| **Where** | In **your own repository** (the one you use for the autograded exercises), in a `project/` folder. |
| **How** | Send the instructor the link to the file before the deadline announced in class, through the same channel as the exercises (see [Communication and delivery](../README.md#communication-and-delivery)). |
| **When** | Before the dashboard session (session 7). The exact date is announced in class. |
| **Who** | Individual. You may discuss ideas with classmates, but the dataset, the hypotheses and the design are yours. |

Nothing in this deliverable is autograded: the instructor reads it and returns written
feedback, which you incorporate before the brief becomes the first chapter of your AB.

## 2. Choose your open dataset

The project runs on an **open dataset that you choose**. Open means that the licence allows
you to download, analyse and publish results from it, with attribution. Lesson 02 listed the
portals; the most useful ones are:

| Portal | Where | Good for |
|---|---|---|
| datos.gob.es, INE | datos.gob.es, ine.es | Spanish public sector and official statistics |
| EU Open Data, Eurostat | data.europa.eu, ec.europa.eu/eurostat | EU and member-state official data |
| City portals | datos.madrid.es, opendata-ajuntament.barcelona.cat and others | Mobility, environment, tourism, services, with dates and districts |
| World Bank Open Data | data.worldbank.org | Country and sector indicators over time |
| Kaggle, UCI | kaggle.com/datasets, archive.ics.uci.edu | Community and teaching sets; check the licence of each one |
| Google Dataset Search | datasetsearch.research.google.com | Searches everybody else's catalogues |

### Eligibility criteria

Your dataset must meet **all** of these. If it does not, choose another one or combine two
sources (for example, a city dataset joined with weather or calendar data).

| Criterion | Minimum | Why |
|---|---|---|
| Licence | Open licence stated on the portal (CC-BY, ODbL, public domain, or the portal's own open licence) | You will publish charts and a report built on it |
| Documentation | A data dictionary or column description exists | A column you have to guess is a column you cannot defend |
| Size | At least 5,000 rows after loading, or several files that add up to it | Enough to split, aggregate and model |
| Time | At least one date or period column covering 12 months or more | Trends, seasonality and a train/test split in time |
| Dimensions | At least three categorical columns you can filter and group by (region, category, channel, segment…) | A dashboard needs slicers; a model needs features |
| Measures | At least two numeric columns that mean something to the business | KPIs for the dashboard, targets for the model |
| A target | At least one column, or one derived from the others, that you could predict or classify in block 3 | The same dataset must carry you into modelling |
| Format | CSV, Excel, Parquet, JSON or an API with a documented endpoint | It has to load with pandas in lesson time |

Red flags: no licence; a single aggregated number per year; a dataset that is only a list of
names or addresses; a dataset so clean and famous (Titanic, Iris) that there is no business
problem left to frame.

### The dataset card

Include this table in your brief, filled in. It is the source map that lesson 02 asked you to
start the day you download a file.

| Field | Your answer |
|---|---|
| Name | |
| Publisher and URL | |
| Licence (exact name and link) | |
| Download date and version or last update | |
| Grain: what is one row? | |
| Period covered | |
| Size: rows × columns, MB | |
| Key columns: dates, dimensions, measures, candidate target | |
| Known quality issues you already spotted (nulls, duplicates, encodings, units) | |
| Other sources you plan to join, if any | |

## 3. Describe the business problem

A dataset is not a problem. Before you draw a single chart, write down who would use your
work and what they would decide with it. The organisation can be the real publisher of the
data (a city council, a health service, a transport operator) or a plausible company that
would consume it (a retailer deciding where to open a store, an insurer pricing a risk).

### 3.1 Organisation, department and stakeholder

- **Organisation**: who it is and what it does, in two or three sentences.
- **Department**: the unit whose efforts the dashboard will focus. Be specific: not "the
  company", but "the field operations team of 12 people that rebalances bikes between
  stations".
- **Stakeholder**: the person who reads the dashboard and takes the decision. Their role, how
  often they look at it, and what they can actually change.

### 3.2 The decision to support

One sentence: *"With this, the stakeholder will decide …"*. If you cannot complete the
sentence, the problem is not framed yet. Then state the constraints: budget, time, legal or
ethical limits, data that is not available.

### 3.3 Hypotheses

Write **two to four hypotheses**. A hypothesis is a claim about the data that, if true,
changes the decision. Each one follows this template:

| | |
|---|---|
| **H1** | *Statement*: what you believe is true. |
| Metric | The number that confirms or refutes it, with its definition. |
| Expected direction | What you expect to see (higher, lower, concentrated in…, growing…). |
| How you test it | The chart, table or statistic from lessons 03 to 05 that answers it. |
| If true → | What the stakeholder does. |
| If false → | What the stakeholder does instead. |

Avoid hypotheses that are true by construction ("sales are higher in December") unless the
decision that follows is non-obvious. A good hypothesis is one you are genuinely unsure
about.

### 3.4 KPIs

List **three to six KPIs** the dashboard will track, each with: definition and formula,
grain (per day, per store, per district…), the dimension used to compare, and a target or
service level if one exists. At least one KPI must connect directly to one hypothesis.

## 4. Design the solution

### 4.1 Solution type

Say what kind of thing you are going to build. Pick one, or combine two and say which is
the main one:

- **Management dashboard**: KPIs, filters and a data story for the stakeholder, refreshed on a
  schedule. The minimum for this course.
- **Analytical engine**: rules or a model that turns the data into a ranking, a score, an
  alert or a forecast the department acts on (which stations to rebalance first, which
  claims to review, how many staff a shift needs). The dashboard then shows its output.
- **Decision support tool**: the engine plus a what-if or recommendation layer that lets the
  stakeholder compare alternatives.

For whichever you choose, describe **inputs → logic → outputs** in a short paragraph. The
logic can still be a sketch (block 3 will fill it in), but the input and the output must be
concrete.

### 4.2 General architecture

Draw the path from the open data to the stakeholder's screen as a set of layers. Use the
template below (GitHub renders Mermaid diagrams inside Markdown) or any diagramming tool,
and export the image into your repository if you use one.

```mermaid
flowchart LR
    A[Source<br/>open data portal, CSV / API] --> B[Ingestion<br/>download script, pandas]
    B --> C[Cleaning & quality<br/>types, nulls, duplicates, outliers]
    C --> D[Data model<br/>fact table + dimensions, parquet]
    D --> E[Analytics / engine<br/>KPIs, rules, model]
    E --> F[Dashboard<br/>Power BI or plotly / Streamlit]
    F --> G((Stakeholder<br/>decision))
```

Under the diagram, one line per layer:

| Layer | What it does in your project | Tool | Refresh |
|---|---|---|---|
| Source | | | |
| Ingestion | | | |
| Cleaning & quality | | | |
| Data model | | | |
| Analytics / engine | | | |
| Dashboard | | | |

Then state: how often the data is refreshed and by whom; what happens when the source
changes format; where the code and the data live (your repository, a folder, a database);
and the two or three largest risks (data stops being published, licence changes, privacy of
granular records, a join that does not match).

### 4.3 A worked example

Dataset: a city's public bike-sharing trips, one row per trip, with start and end station,
timestamps and user type, published monthly under an open licence. Joined with the city's
hourly weather dataset.

- **Department**: field operations, which moves bikes between stations with three vans.
- **Stakeholder**: the operations supervisor, who plans each day's rebalancing route at 6:00.
- **Decision**: which stations to refill first each morning, and whether a fourth van is justified.
- **H1**: on weekdays, trips concentrate in the 7:00 to 9:00 window from residential to business districts. Metric: share of trips per hour and origin district. If true, refill residential stations before 7:00.
- **H2**: rain cuts demand by more than 30%. Metric: trips per hour on rainy vs dry hours, same weekday and month. If true, cancel rebalancing on forecast-rain days and save the van hours.
- **KPIs**: trips per day; share of hours a station is empty; average trip duration; trips per van hour.
- **Solution type**: analytical engine. Inputs: trips, weather, station capacity. Logic: a demand forecast per station and hour (block 3). Output: a ranked list of stations to refill, shown on the dashboard every morning.
- **Architecture**: monthly CSV download → pandas ingestion script → cleaned parquet with a trips fact table, a station dimension and a date dimension → KPIs and forecast → Power BI dashboard refreshed daily; the supervisor reads it on a tablet in the van.

## 5. Self-check before you hand in

Every deliverable is graded on two dimensions, **technical** and **business**, and both count
the same. Use this list to place your brief:

| Criterion | Pass | Merit | Distinction |
|---|---|---|---|
| Dataset | Eligible dataset, dataset card complete, licence cited | Quality issues already quantified; a second source identified to join | Limits of the data (bias, coverage, granularity) discussed and their effect on the decision stated |
| Problem framing | Organisation, department and stakeholder described | The decision and its constraints explicit; alternatives to a data solution considered | Problem placed in the organisation's strategy; who else is affected and how |
| Hypotheses & KPIs | 2 to 4 hypotheses with a metric; KPIs listed | Each hypothesis has a test and a consequence either way; KPIs tied to process performance | Hypotheses prioritised by value; KPIs with targets, trade-offs between them explained |
| Solution & architecture | Solution type chosen; all layers of the diagram filled | Inputs, logic and outputs concrete; refresh, ownership and risks stated | Design justified against alternatives; privacy, legal and ethical implications addressed |
| Communication | Structured document, within length, sources cited | Readable by the stakeholder without a data background | One page a manager could act on; every number has a source |

## 6. What happens next

1. You receive written feedback on the brief within the week after the deadline.
2. You correct it; the corrected brief is chapter 1 of your Assignment Brief.
3. On the dashboard session you start building the dashboard on your dataset, against your
   KPIs and hypotheses. Blocks 3 and 4 reuse the same dataset and the same architecture
   diagram, which you will update as the project grows.

Questions about the content of this brief go to class or to a GitHub Issue, so that the
whole group benefits. Anything personal goes by email, as listed in the README.
