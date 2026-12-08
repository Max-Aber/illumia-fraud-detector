# Illumia: AI Fraud Detection for Campus ID Transactions

A machine learning system that finds suspicious activity in campus ID card and payment transactions, and shows it to campus staff on a dashboard ranked by risk, with a plain-language reason for every flag.

This is a University of San Diego (Shiley-Marcos School of Engineering) senior design project, built for **Illumia**, the campus commerce and credential company formed from Transact Campus and CBORD.

> **Status:** Design phase. Requirements, architecture, data model, and interaction flow are complete. We are collecting data from Illumia, and no code has been written yet. This README describes the planned system and will be updated as it is built.

---

## The problem

Universities process thousands of campus ID transactions every day across dining halls, stores, vending machines, residence halls, libraries, parking, and access-controlled buildings. Most of that activity is normal, but problems like stolen IDs, shared cards, misused meal-plan funds, and duplicate charges are easy to miss. Today they are usually caught by manual review or simple rules, and every campus handles it differently.

Our goal is to give campus staff a faster, consistent way to catch suspicious activity, while protecting student privacy and keeping false alarms low.

## What the system will do

- **Detect suspicious card activity**, such as:
  - Duplicate charges (the same amount at the same register seconds apart)
  - Spending at unusual times or in unusual amounts for that card
  - Rapid-fire spending in a short window
  - Unusual building access patterns that could point to a stolen or shared card
- **Give each flag a risk score from 0 to 100**, so the most urgent activity is reviewed first.
- **Explain every flag in plain language**, for example "Two charges of $8.50 at the same register 20 seconds apart" instead of a raw model score.
- **Let staff review each flag** and record whether it was real or a false positive. These reviews are saved and used to measure and improve accuracy.
- **Protect student privacy** by anonymizing every transaction before it is analyzed. No names or personal details are stored.

## How it works

The system uses an **event-driven design**. Every card swipe or purchase is treated as an "event" that flows through a pipeline:

```
Campus card data
      │
      ▼
Ingestion service ── cleans and anonymizes each transaction
      │
      ▼
Event broker ─────── passes each event to every detector
      │
      ▼
Fraud detectors ──── rules and machine learning models check the event
      │
      ▼
Risk scoring ─────── combines results into a 0–100 score and a plain-language reason
      │
      ▼
PostgreSQL database ─ stores events, flags, and staff reviews
      │
      ▼
Staff dashboard ──── flagged activity ranked by risk, reviewed by staff
```

**Why event-driven?** Each detector works on its own and picks up events from the broker. That means adding a new kind of fraud check is as simple as adding a new detector, without changing the rest of the system. It also lets us score each transaction within a few seconds of it happening, instead of catching fraud hours later in a nightly batch job. The tradeoff is that there are more moving parts to set up and debug.

### Main components

| Component | What it does |
|---|---|
| **Ingestion service** | Receives campus card transactions, cleans them, and replaces names and student ID numbers with an anonymized ID. |
| **Event broker** | A message queue that delivers each transaction to every fraud detector. |
| **Fraud detectors** | Independent checks for each fraud type. Some are simple rules (like duplicate charges) and some are machine learning models that learn each card's normal behavior and spot activity that doesn't fit. |
| **Risk scoring** | Combines detector results into a single 0–100 risk score and writes a plain-language reason. |
| **Database (PostgreSQL)** | Stores anonymized card activity, detection results, and staff reviews. |
| **Staff dashboard** | A web dashboard where authorized staff see flags ranked by risk, look at the related activity, and record their decision. |

### How the machine learning fits in

Real fraud is rare, so there are very few labeled examples of it to learn from. Instead of only learning from past fraud, the models learn what **normal** activity looks like for each card (when, where, and how much it is usually used) and flag activity that is far from that pattern. This is called **anomaly detection**. Planned techniques include behavioral profiling, clustering, and time-series analysis.

Staff reviews (real fraud vs. false positive) are saved, so over time we can measure accuracy and tune the system.

## Tech stack

| Layer | Tool |
|---|---|
| Language | Python |
| Backend API | FastAPI |
| Event broker | Redis Streams |
| Database | PostgreSQL |
| Machine learning | pandas, scikit-learn |
| Dev tools | VS Code, Jupyter Notebooks, GitHub, Docker |
| Reporting (optional) | Power BI, which Illumia already uses |
| Data | Anonymized Illumia transaction data |

## Repository structure

The project is in the design phase, so most folders below are planned and will be added as we build.

```
illumia-fraud-detector/
├── README.md            # This guide
├── docs/
│   └── progress-report.pdf   # Requirements, user stories, design plan, all diagrams, ERD, dashboard prototype
├── ingestion/           # (planned) Cleans and anonymizes card transactions
├── detectors/           # (planned) One module per fraud check: duplicate charge, rapid succession, unusual spending
├── scoring/             # (planned) Combines detector results into a 0–100 score and plain-language reason
├── api/                 # (planned) FastAPI backend that serves flags to the dashboard
├── dashboard/           # (planned) Staff web dashboard
├── db/                  # (planned) PostgreSQL schema and migrations
├── notebooks/           # (planned) Data exploration and model experiments
└── docker-compose.yml   # (planned) Runs Redis, PostgreSQL, and the services locally
```

## Getting started (planned)

There is no runnable code yet. Once the first services are in place, setup will look like this:

1. Install [Docker](https://www.docker.com/) and Python 3.11+.
2. Clone the repo:
   ```bash
   git clone https://github.com/Max-Aber/illumia-fraud-detector.git
   cd illumia-fraud-detector
   ```
3. Start Redis and PostgreSQL:
   ```bash
   docker compose up -d
   ```
4. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Run the API and open the dashboard (exact commands will be added here).

Illumia's data is anonymized and is **not** committed to this repo.

## Data model

The database is split into two halves.

**Card activity**
- **Institution**: a client university. Every table is scoped to an institution, so several universities can share one system without their data mixing.
- **Cardholder**: an anonymized person. Stored only by an anonymized ID, with no names or personal details.
- **Credential**: a physical card or mobile ID belonging to a cardholder. A cardholder can have more than one.
- **Card event**: a single swipe or purchase, recording which credential was used, where, and when.
- **Location**: where the event happened (dining hall, store, building, and so on).

**Detection results**
- **Detection rule**: a type of suspicious activity, such as duplicate charges.
- **Flag**: created when a rule catches something. Holds the risk score and the plain-language reason.
- **Flag event**: links a flag to the card events that caused it.
- **Review**: a staff member's decision on a flag (real or false positive). Each flag can have only one review.
- **Staff user**: the authorized staff member who made the review.

**Key design choices**
- Card activity is kept separate from detection results, so new fraud types can be added as new detection rules without changing the database structure.
- Each event keeps Illumia's original transaction ID with a unique constraint, so re-importing the same data never creates duplicates, while real duplicate charges (two separate transactions) are still kept and detected.
- One review per flag prevents conflicting decisions and lets us calculate the false positive rate over time.

## Who it's for

| User | What they need |
|---|---|
| **Campus Card Activity Reviewer** | Non-technical staff who review flagged payment activity. They need flags ranked by risk, plain-language reasons, and filters by location type (dining, vending, and so on). |
| **Public Safety / Access Control Staff** | Staff responsible for building and campus security. They need to see where and when flagged activity happened, a cardholder's recent history, and flags grouped by location and time. |
| **Illumia Data Scientist** | Needs access to data on suspicious activity to analyze trends and to train and test models. |

## Requirements

**Must have**
- Flagged transactions ranked by risk level
- A plain-language reason for every flag
- Where and when flagged activity happened
- A cardholder's recent activity history, reached through a flag
- Access to suspicious activity data for analysis

**Nice to have**
- Filter flags by location type
- Flags grouped by location and time
- Export of suspicious transaction logs for model training and testing

**Non-functional**
- **Security:** only anonymized data is used, and no personal student information is stored.
- **Performance:** flags load on the dashboard within a few seconds, and false positives stay low enough that reviewers aren't overwhelmed.
- **Usability:** the dashboard is usable by staff with no technical background.
- **Extensibility:** new types of suspicious activity can be added later.
- **Documentation:** setup instructions, an explanation of how the model and risk scores work, and a short user guide for dashboard users.

## Privacy and ethics

- **Anonymized from the start.** Transactions are anonymized at ingestion, before any detector or database sees them. Only the fields needed for detection are kept.
- **A flag is not an accusation.** A high score means "worth a closer look." The system never acts on its own, such as freezing a card. A person always reviews the flag and records the decision.
- **Fraud detection, not surveillance.** Staff reach a cardholder's history through a flag, not by searching for any student. Every review is logged so access can be audited.
- **Watching for unfair flags.** Students with unusual routines (night-shift workers, athletes, commuters) could be flagged more often. We will track false positive rates and check whether certain locations or times are flagged too often. Because no demographic data is stored, we cannot test directly for bias against specific groups, and we state this as a known limitation.
- We follow Illumia's and each university's data rules, including student privacy laws such as FERPA.


## Key challenges

- **Accurate detection:** catching real fraud while keeping false positives low.
- **Rare fraud data:** finding fraud when there are very few known examples to learn from.
- **Real-time scoring:** scoring each transaction within seconds.

## Evaluating the model

We plan to measure performance offline on held-out data using standard metrics:

- **Precision**: of the transactions we flagged, how many were really suspicious.
- **Recall**: of the truly suspicious transactions, how many we caught.
- **F1-score**: a balance of precision and recall.
- **ROC-AUC**: how well the risk score separates suspicious from normal activity across all thresholds.
- **False positive rate over time**, from staff reviews.


## Documentation

The full design documentation is in the progress report: [`docs/progress-report.pdf`](docs/progress-report.pdf).

| Section | Page |
|---|---|
| Project summary, problem statement, stakeholders | 2 |
| User stories and non-functional requirements | 3–4 |
| Ethical and accessibility considerations | 4–5 |
| Class and package diagrams | 5 |
| Sequence and activity diagrams | 6 |
| Software architecture | 7 |
| Data architecture (ERD) | 7–8 |
| Dashboard prototype | 8–9 |
| Proposed development environment | 9 |

## Project management

We plan and track work in Jira using Scrum sprints:
[COMP 491 – Illumia USD board](https://illumia-usd.atlassian.net/jira/software/projects/SCRUM/boards/1)

- **Sprint 1 (complete):** requirements, user stories, ethics and accessibility, system diagrams, database design, dashboard prototype, tech stack.
- **Next:** data ingestion and anonymization, first rule-based detectors, database setup.

## Team

University of San Diego, Shiley-Marcos School of Engineering, Senior Design

- Aman Thorat
- Kassandra Muñoz
- Maximo Babun
- William Sampson

**Client:** Illumia
