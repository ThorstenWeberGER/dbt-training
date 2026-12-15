![dbt Training: a 16-module dbt course in three tiers, with slides, exercises and one dbt project you build step by step. The course map shows every module by name, Tiers 1 and 2 with slides and exercises, Tier 3 planned, and the project's seeds, staging, silver and gold layers](docs/hero-banner.png)

# dbt Training for a Data Team

> **For Recruiters:** I designed this 16-module dbt curriculum and delivered it to my team over 8 weeks. It's evidence of both deep dbt expertise and the ability to teach it.

This repo is a hands-on dbt Core curriculum, from first principles to production patterns. It runs on a Snowflake and medallion architecture stack. It covers 16 modules in three tiers.

---

## Purpose

This is a complete training resource, not a runnable dbt project. It holds everything you need to deliver the curriculum or study it on your own:

- lesson plans
- slide decks
- a hands-on coding project
- reference data
- trainer guides

---

## Audience

The course targets these readers and assumes this knowledge:

- **Primary:** Data analysts and analytics engineers new to dbt who already know SQL
- **Secondary:** Trainers and team leads delivering the sessions
- **Assumed knowledge:** Basic SQL, familiarity with a data warehouse (Snowflake preferred), version control basics (git clone, commit, push)

---

## Scope

### Covered

The 16 modules fall into three tiers:

| Tier | Modules | Topics |
|------|---------|--------|
| Foundations | 1-7 | Why dbt, local setup, Jinja basics, materializations, sources, testing, documentation |
| Working Effectively | 8-12 | Seeds & variables, Jinja & macros, SCD2/snapshots, selectors & tags, CI/CD and slim CI |
| Production & Advanced | 13-16 | Advanced testing, custom macros, governance, production patterns |

**Tiers 1 and 2 (Modules 1-12)** have full lesson content. Every module has a lesson plan and a slide deck, and both tiers have exercise guides and exercise branches. Tier 3 (Modules 13-16) is planned. It has no content or branches yet.

### Not covered

The course leaves out these topics:

- dbt Cloud (the course uses dbt Core)
- Orchestration (Airflow appears as context, but the course doesn't teach it)
- Snowflake administration
- Power BI / BI layer development

---

## Repository layout

Here's where each part of the course lives:

```
dbt-training/
│
├── handouts/
│   └── module_XX_[topic].md      Detailed lesson plans, Modules 01-12 (module_01_what_is_dbt.md to module_12_cicd_slim_ci.md)
│
├── presentation/
│   ├── module_XX.md              Slidev decks mirroring each lesson plan (module_01.md to module_12.md)
│   ├── course_overview.md        Course overview deck (Slidev)
│   ├── launcher.js               Local page that lists the decks and starts the one you pick (npm run launcher)
│   ├── present.ps1               Windows shortcut for npm run launcher
│   ├── components/               GlobalBottom.vue: "Overview" link from a deck back to the launcher
│   ├── resources/                Images used in the decks
│   ├── package.json              Slidev dependency manifest and npm scripts
│   └── slidev.config.ts          Slidev configuration
│
├── excercises/
│   ├── README.md                 How to set up and run the exercise project (Snowflake or DuckDB)
│   ├── guide_participants_tier1.md  Participant guide: step-by-step exercises, Modules 01-07
│   ├── guide_participants_tier2.md  Participant guide: exercises for Modules 08-12
│   ├── guide_trainer_all.md      Trainer guide: expected outcomes, common mistakes, verify commands
│   ├── dbt_project.yml           dbt project config handed to participants
│   ├── packages.yml              dbt package dependencies (dbt_utils)
│   ├── profiles.yml.example      Snowflake and DuckDB connection template (copy to ~/.dbt/profiles.yml)
│   ├── requirements.txt          Python packages: dbt-core, dbt-snowflake, dbt-duckdb
│   ├── models/                   Staging, Silver and Gold models
│   ├── macros/                   Project macros
│   ├── snapshots/                SCD2 snapshot for Module 10
│   └── seeds/                    Bronze CSV data and lookup tables loaded via `dbt seed`
│
├── resources/
│   ├── reference.md              Book-to-module mapping (Analytics Engineering with dbt, O'Reilly)
│   ├── Data_Quality_Validation.md Data quality validation framework and patterns
│   ├── dbt_mindmap_light.png     Curriculum mind map image
│   ├── dbt_mindmap.jsx           React mind map of the full curriculum
│   ├── dbt_quality_validation.tsx React data quality validation demo component
│   ├── mindmap.html              Standalone HTML viewer for the mind map
│   └── quality.html              Standalone HTML viewer for the validation demo
│
├── docs/
│   ├── dbt_training_agenda_bloomwell.md  Full 16-module agenda with durations and goals
│   ├── dbt_training_methodology.md       Delivery framework and pedagogical approach
│   ├── session_retrospective.md          Lessons learned while building the curriculum
│   ├── checklist.md                      Configuration reference for new dbt projects on Snowflake
│   ├── claude_plan_to_create_tier2.md    The plan used to build Tier 2 (Modules 08-12)
│   └── hero-banner.png                   README banner, rendered from hero-banner.html by render_banner.py
│
├── pdfs/                         PDF copies of the handouts, exercise guides, resources and slides
├── convert_to_pdf.py             Builds those PDFs from the Markdown files (uses Microsoft Edge)
├── linkedin-promo/               LinkedIn article and post about the course
└── CLAUDE.md                     AI assistant instructions for this repo
```

---

## Key documents

Start with the document that matches your role:

| Document | Who reads it | What it contains |
|----------|-------------|-----------------|
| `docs/dbt_training_agenda_bloomwell.md` | Trainers, team leads | Full 16-module curriculum, durations, learning goals |
| `docs/dbt_training_methodology.md` | Trainers | How to structure and deliver sessions, the pedagogical framework |
| `handouts/module_XX_[topic].md` | Trainers, self-study | Detailed lesson plan: recap → theory → live demo → exercise → debrief |
| `presentation/module_XX.md` | Trainers (present) | Slidev deck for the session, mirrors the lesson plan |
| `excercises/guide_participants_tier1.md` | You (participant) | Step-by-step coding exercises building one dbt project across Modules 01-07 |
| `excercises/guide_participants_tier2.md` | You (participant) | Exercises for Modules 08-12 on the same project |
| `excercises/guide_trainer_all.md` | Trainers | Per-step expected outcomes, deliberate bugs explained, verify commands |
| `resources/reference.md` | Self-study | Chapter-to-module mapping for the O'Reilly dbt book |

---

## Requirements summary

You need these tools to run the slides and the exercises:

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 20.19+ or 22.12+ | Run Slidev |
| npm | ≥ 8 | Install Slidev packages |
| dbt Core | 1.11 (pinned in `excercises/requirements.txt`) | Run exercises |
| Snowflake account | N/A | Target for exercises |
| git | any | Clone and work with the repo |

To install dbt Core with the Snowflake and DuckDB adapters, run `pip install -r excercises/requirements.txt`. `excercises/README.md` has the full setup, including the Python version.

---

## The hands-on project (`excercises/`)

You'll build one dbt project step by step across Modules 01-07. You start from a partly built scaffold: a broken staging model and four untested Silver models. You add the staging layer, tests and documentation one session at a time. In Tier 2 (Modules 08-12), you keep working on the same project.

dbt needs a connection before you can run anything. So before you start, copy the connection template and set it up for your environment:

```bash
cp excercises/profiles.yml.example ~/.dbt/profiles.yml
# Edit ~/.dbt/profiles.yml: set account, user, role, warehouse, database, schema
dbt debug   # run from inside excercises/; all checks must pass before Module 03
```

> `profiles.yml` holds your credentials. It's gitignored, and you must never commit it.

---

## Slidev: installation and usage

The slide decks in `presentation/` use [Slidev](https://sli.dev). It's a Markdown-based presentation framework that runs in the browser.

### Requirements

You need:

- **Node.js** 20.19+ or 22.12+ (`node --version` to check)
- **npm** 8 or later (`npm --version` to check)

### Install

```bash
cd presentation
npm install
```

This installs Slidev and its dependencies into `presentation/node_modules/`. You only do this once.

### Start a presentation

```bash
cd presentation
npx slidev module_01.md
```

Slidev starts a local dev server and opens the slides in your browser at `http://localhost:3030`. Edit the `.md` file and the browser updates live.

To open a different module, replace the filename:

```bash
npx slidev module_06.md
npx slidev course_overview.md
```

### Present in fullscreen

Press `F` in the browser to enter fullscreen. Use the arrow keys or swipe to move between slides. Press `O` for the slide overview and `D` to toggle dark mode.

### Export to PDF

```bash
npx slidev export module_01.md --output module_01.pdf
```

PDF rendering needs Playwright (`npx playwright install`). You can also use the browser's Print → Save as PDF in presentation mode.

### Build as static HTML

```bash
npx slidev build module_01.md --out dist/
```

This builds a standalone `dist/` folder you can serve from any static host.

---

## Contributing

When you add lesson content, use Modules 01-07 as the style reference. Every lesson plan has the same five parts: Opening Recap → Theory Block → Live Demo → Hands-on Exercise → Debrief. Slide decks mirror the lesson plan in Slidev format. `CLAUDE.md` holds the content rules: no company-specific names, no credentials.
