# SkillMatch — Bishkek MVP

Web prototype helping students in Bishkek see which IT internships and junior roles match their skills, calculate score gains from missing skills, and get a step-by-step weekly learning roadmap.

Everything runs in a single offline HTML file. No backend, no API keys, no build step.

**Live demo:** [https://kanzzkg.github.io/skillmatch-bishkek-mvp/](https://kanzzkg.github.io/skillmatch-bishkek-mvp/)

---

## Core Features & 3-Step Flow

### Step 1 — Profile

Pick a target track, tick the skills you already have, and the service builds your competency profile.

- **111 competencies** across 10 categories (markup, frontend, backend, databases, DevOps, QA, analytics, design, management, other)
- **293 aliases and synonyms** in Russian and English — `эксель` → Excel, `постгрес` → PostgreSQL, `питон` → Python, `responsive` → Адаптивная вёрстка
- **Implied base skills** (IMPLIES graph, 42 links): PostgreSQL counts as SQL, React as JavaScript, Selenium as Testing, Django as Python
- **Autocomplete with validation** — only skills from the catalogue can be added, so random input such as `Asd` is rejected with a clear hint
- **Experience text extraction** — paste a free-form description of your projects and the parser pulls recognised skills out of it
- **Demo profile** — one click loads a realistic second-year student stack for a live demonstration
- **RU / EN toggle** — the whole interface, vacancy cards, tracks, demo profile and learning plan switch instantly, with no page reload and no loss of selected skills

### Step 2 — Internship Match

19 Bishkek positions, sorted by match percentage.

- **16 real vacancies and internships** collected from open sources: hh.kg, internlabs.o.kg, industry media (the-tech.media), hirehi.ru — **manually verified Dec 14, 2026**
- **3 portfolio demo cases** for training purposes, clearly labelled as such
- Every card shows a **Real vacancy / Demo case** badge, pay or stipend, work format, source name, verification date and an **external source link** (`target="_blank" rel="noopener"`)
- 10 internships and 9 junior roles across 14 companies, filterable by level (All / Internships only / Junior)

**Transparent scoring formula:**

```
score = 75% × (required skills matched / required total)
      + 25% × (nice-to-have matched / nice-to-have total)
      + 8%  bonus if the position matches your chosen track
```

100% is awarded only when every skill of the position is covered, including nice-to-have ones.

**Marginal gain per missing skill** — for each gap the prototype computes how much the match would grow if that single skill were closed, so the student sees which skill is worth learning first (for example: PHP +18%, C# +8%, SQL +8%).

An expandable **"How the scoring model works"** panel on this screen explains the model to reviewers, with counts read directly from the data structures.

### Step 3 — Learning Plan

The core value of the product: a concrete 4–8 week plan to close the gaps, not just a list of vacancies.

- A **weekly roadmap** generated strictly from the missing skills of the selected position
- For 13 key skills (SQL, Python, Git, REST API, React, JavaScript, HTML, CSS, Figma, Testing, Test cases, Excel, Pandas) each card carries **four learning stages** plus **named free resources with links** — SQLBolt, Mode SQL Tutorial, sql-ex.ru, javascript.info, MDN, web.dev, react.dev, roadmap.sh, Learn Git Branching, Pro Git, freeCodeCamp, Postman Learning Center, Figma Learn, Microsoft Learn, Kaggle Learn
- Every one of the 45 skill cards includes a **portfolio mini-project** and an effort estimate in hours
- A summary panel shows the plan length: weeks and total hours
- **Instant score recalculation** — ticking a step off immediately raises the match percentage for that position
- At 100% match the plan is replaced by a technical interview checklist

---

## Architecture & Technical Approach

**Single standalone offline HTML/JS file.** `index.html` holds the markup, styles, data and logic: vanilla JavaScript, no framework, no bundler, no dependencies. Zero backend setup friction — open the file and it works, including with no internet connection. All recalculation happens client-side and instantly.

This is a **data-driven competency-matching and roadmap MVP, not a thin chatbot wrapper.** The matching is a deterministic, inspectable algorithm: a competency catalogue, a synonym dictionary, a graph of implied base skills, a weighted score and a marginal-gain calculation per skill. Every number on the screen can be traced to the code.

Data model inside `index.html`:

| Structure | Purpose |
|---|---|
| `CATALOG` | 111 competencies with categories |
| `ALIASES` | 293 synonyms and spelling variants (RU / EN) |
| `IMPLIES` | 42 base-skill implications |
| `VACANCIES` | 19 positions with required / nice-to-have skills, pay, format, source, verification date |
| `LEARN` | 45 skill cards: mini-project, resource, hours |
| `DEEP` | 13 deepened skills: four stages plus free resource links |
| `STR`, `EN_*` | Localisation layer; internal keys stay canonical, only display text is translated |

### V2 Roadmap

1. **LLM semantic skill extraction** — pull requirements out of free-form vacancy text instead of a hand-filled skill list
2. **Live job link and freshness tracking** — check whether a vacancy is still open and refresh source links automatically
3. **Job Authenticity Score** — a trust and freshness score for a posting based on age, source and completeness of requirements

---

## How to Run Locally

No installation, no dependencies.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

Then open `index.html` by double-clicking it, or in any modern browser (Chrome, Firefox, Safari, Edge). It works offline — only the external learning-resource links and the web font need a connection.

Optionally serve it over a local HTTP server:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Live Demo via GitHub Pages

1. Push `index.html` and `README.md` to the repository root
2. Go to **Settings → Pages**
3. Under **Source** choose **Deploy from a branch**, pick branch `main` and folder `/ (root)`, then **Save**
4. Wait about a minute and open `https://<your-username>.github.io/<your-repo>/`

`index.html` at the repository root is served as the entry page automatically.

---

## Data Transparency

Real vacancies were collected by hand from open sources on **December 14, 2026** and are labelled with their source and verification date in the interface. Job postings expire: links lead to the source site, and a position may already be closed by the time you open it. Positions marked **Demo case** are training examples and are not real job offers.
link for figma https://www.figma.com/design/MGkLSuJiU2pENnoFRXl959/CareerMatch-%E2%80%94-Hackathon-Demo?t=3fSAcsKReiwbRTcP-1
