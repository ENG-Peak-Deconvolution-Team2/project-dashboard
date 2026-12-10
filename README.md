# Peak Deconvolution — Team 2 Dashboard

Project title: **AI-Driven Peak Deconvolution with Explainable AI for Detection and Quantification of Voltammetric Biomarker Signals** (set 2026-10-15).

[Open dashboard](https://eng-peak-deconvolution-team2.github.io/project-dashboard/) · [Edit project data](https://github.com/ENG-Peak-Deconvolution-Team2/project-dashboard/edit/main/data/project.json)

**Last verified: 2026-10-15.**

An English project dashboard exclusively for **Team 2 — Machine learning**.
Members: Hıba Berchane (BME) and Hasan Oruçlar (EEE), presented with equal prominence.

## Sections

| Section | Route | Content |
|---|---|---|
| Overview | #overview | Latest update, programme timeline, next presentation and selected-week tasks |
| Project plan | #plan | Gantt schedule (open by default), work packages (status, % progress, team members) and risk/solution records |
| Presentations | #presentations | Weeks 3, 5, 7, 10, 12 and 14 as disclosures; the next review is open |
| Results & resources | #results | Three full-width tabs: Experiments & results, Library (planning workbook, datasets, literature; `#resources`) and Measurement campaign (`#measurements`: LDPV-v6 dataset explorer by default, measurement log as the second view) |
| Team | #team | Logged hours per member and work package, assigned work, threads, decisions and meetings |

Below the five sections the sidebar links to the analysis website, VoltEPIC
(WP6, https://eng-peak-deconvolution-team2.github.io/voltepic/), in a new tab.

The five panel shells and their navigation buttons are static HTML. Plan content
is rendered from `data/project.json`. The Team page also reads the dashboard
repository's GitHub issues (see [Team page](#team-page)); there is no other backend
and no browser editor. The old `#journal` link opens Team.

Project plan uses native expandable sections, without additional tabs. Existing
links to `#schedule`, `#packages`, `#risks` and `#resources` still open the relevant
section within its new parent page. Package links also expand the requested
work package. Navigation does not clone or move any panels at runtime.

## Plan authority and interpretation

- Task names, weeks, package titles and department responsibilities follow
  `ENG/excel/PeakDeconv_Gantt_Chart.xlsx` in the research workspace.
  The dashboard contains 6 packages, 25 tasks and 15 planning weeks (workbook revised
  2026-10-14: WP3.1 renamed Detection, WP3.2–3.3 one week longer, WP5 split into five tasks).
- Presentation weeks are explicitly marked **PRESENTATION** in row 9 of the
  Gantt chart sheet: weeks **3, 5, 7, 10, 12 and 14**.
- Week 8 is the midterm. No tasks are scheduled in weeks 1 or 8.
- The week selector chooses a position in the plan, not the current calendar
  week. No semester start date has been assumed.
- Presentation expectations are **proposed Team 2 briefing content**, derived
  from the scheduled tasks. They are not a copied supervisor rubric or a claim
  that those tasks are complete. Confirm and edit them as requirements develop.
- Risk records are **potential scenarios and proposed responses**. Their initial
  status is `To review`; severity, occurrence and owner acceptance are not
  inferred. `suggestedOwner` identifies a proposed departmental lead.
- The Gantt workbook (revision of 2026-10-14) is included unchanged in `documents/`. It retains
  its original sheets; the dashboard itself displays only Team 2.
- The dashboard presents both members equally, without a project-lead label,
  following the project owner's display decision on 2026-09-24.
  The three historical decisions follow
  `ENG/excel/WP1_literature_review_cikarildi.md` (2026-09-22).
- Excel changes are not imported automatically. Update JSON and the downloadable
  workbook snapshot together when the plan changes.

## Updating the dashboard

Both collaborators need repository write access. Start from the latest version
of `data/project.json`, edit the required records, update `project.updated`,
and commit to `main`. GitHub Pages republishes automatically. Resolve conflicting
edits instead of replacing the file with an older copy.

Stable identifiers: `team2`, `WP1`–`WP6`, task IDs such as `WP3.1`, risk IDs
such as `R01`, and resource IDs. Keep existing identifiers when editing.

### Task status and outputs

Each task retains `id`, `name`, `weeks`, `owner`, `modelling`, `status`,
`progress`, `contributors` and `outputs`. Status values: `Not reported`, `Planned`,
`In progress`, `Complete`, `Blocked`.

```json
"status": { "team2": "In progress" },
"progress": { "team2": 40 },
"contributors": ["Hıba Berchane", "Hasan Oruçlar"],
"outputs": [{ "label": "Report", "href": "documents/report.pdf" }]
```

This is a schema example, not a recorded output. Upload a real file or supply a
real URL before adding a link. Owner labels remain the Excel assignments:
`BME lead`, `EEE lead` and `BME+EEE`.

`progress` is the percent complete, shown in the status badge. The package
header shows the mean over its tasks; a task without a value counts as 100 when
`Complete` and 0 otherwise. The WP1.3–1.4 values are measured from LDPV-v3 (since 2026-12-07): scans in the set against the plan, single-analyte
PBS blanks included, at most two scans per binary and three per ternary composition counted (61/63 + 46/54 + 27/81 = 134/198);
WP1.2 counts mixtures prepared. The others are estimates from the existing outputs (WP4.4: per-analyte baseline regression on
LDPV-v3 done, deconvolution experiments open). `contributors` lists the members
working on a task; their first names appear under the owner label.

### Presentation records

The `presentations` array contains one record per presentation week:

| Field | Meaning |
|---|---|
| `week` | A week marked as a presentation in `milestones` |
| `title` | Review theme |
| `packages` | Related package IDs, rendered as links |
| `expectations` | Array of proposed talking points |
| `evidence` | Outputs to bring to the review |
| `status` | Presentation record status; initially `Not recorded` |
| `outputs` | Real slide/report links as `{label, href}`; initially empty |

Selecting a planning week updates the next-presentation card and timeline
highlight. Earlier reviews are labelled “Earlier in the plan”, never
automatically marked as presented. Week 15 correctly has no further scheduled
presentation.

### Risk records

The `risks` array contains:

| Field | Meaning |
|---|---|
| `id`, `title` | Stable risk ID and concise description |
| `packages` | Related work-package IDs |
| `trigger` | Early warning |
| `impact` | Potential project impact |
| `mitigation` | Proposed response |
| `fallback` | Fallback plan |
| `suggestedOwner` | Proposed lead; does not assign a person automatically |
| `status` | Review status; initially `To review` |

The initial eight scenarios cover acquisition delays, measurement quality,
data leakage, weak model performance, reference/local-data differences,
explanation reliability, interface output errors and unsupported query answers.
They do not amend scientific protocols or authorise changes to project scope.

### Latest update

`project.updates` is an array of supervisor-facing progress notes. The newest
one is shown at the top of Overview:

```json
"updates": [{ "date": "2026-10-06", "achievement": "First detection baseline on the reference split",
  "evidence": { "label": "Results table", "href": "documents/detection-w3.pdf" },
  "next": "Concentration classification (WP3.2)", "blocker": null }]
```

This is a schema example, not a recorded update. While the array is empty the
card says that no progress update has been recorded.

### Other collections

- `teams`: one object, `team2`, with `name`, `approach`, and
  `members: [{name, department, github}]`. `github` is the account whose Team
  entries count.
- `milestones`: `{week, title, type}`; type is `presentation` or `midterm`.
- `experiments`: `{id, title, team: "team2", dataset, task, model, date,
  metrics: [{name, value, unit}], notes, href}`. Empty until real runs are recorded.
- `resources`: `{id, type, title, description, href, label}`.
  Use null links for descriptions without a downloadable or linked source.
- `decisions` and `meetings`: `{date, title, summary, actions: []}`.
  Actions: `{title, owner, due, status}`.
- `project`: name, description, updated, planVerified, weeks, startDate,
  repositoryUrl and siteUrl. The start date remains null until confirmed.

All JSON text is rendered as text, and links are restricted to HTTP(S) or
same-site relative paths.

### Measurement campaign

`measurements.html` is the English copy of the team's DPV measurement panel:
progress of the single-analyte, binary and ternary stages and every recorded
curve as a plot (no file downloads; raw files stay with the team). It is
generated, not edited by hand:
`data/lokal_data_set_gezgin/build_portal.py` in the research workspace reads the
measurement files and writes it here (about 6 MB, with Plotly and the curves
embedded; about 12 MB once encrypted). Since 2026-11-08 the page is written
encrypted with StatiCrypt (AES-256): without the team password it shows only a
password form. The password is kept in the research workspace, outside version
control. The Measurement campaign tab of Results & resources loads it, full width, in an
iframe the first time the tab opens; `#measurements` opens that tab directly. The page sends its height
and scroll targets to the dashboard with `postMessage`, so the frame has no fixed
height. Opened on its own, the page shows its own header.

### LDPV-v6 explorer

`ldpv-v6.html` opens by default in Measurement campaign. Overview charts scan types and analyte
coverage. Single analyte shows scans by concentration, and Binary and Ternary show coverage
matrices. Select a bar or matrix cell to open the corresponding scans in the explorer.

Data explorer accepts queries such as `MLT 50 HT 10` and provides sliders for recorded concentration
levels. The left chart follows the active scan and the right chart holds pinned curves. Use Pin
curve or Pin beside a scan to add it, and Remove in the pinned list to take it out. The two charts
share the selected signal and potential range and can use the same current scale. Pins are kept
in this browser.
Smoothing is off by default. Savitzky-Golay (9 points, order 3) applies to the plotted signal.
NOVA smoothed uses the recorded instrument channel where it exists, with Raw current selected.

Clear active filters beside the search or choose Search all measurements if the current scope
returns no results. Same electrode lists scans in recording order. Same composition finds the
exact concentration combination across electrodes.

Select two concentrations to sweep recorded levels of the third. The linked cursor reads both
plots at the same potential. Overlay the unsmoothed signal as a reference or use View repeats to
show individual scans at identical potential and current scales.

`ENG/ldpv_v6_explorer/build.py` generates this page in the research workspace from `data/LDPV-v6/scans.csv`
and its corresponding NOVA exports. The dashboard copy uses StatiCrypt with the measurement log's team
password. Each embedded view loads the first time it is opened. The historical measurement log
(`measurements.html`) and LDPV-v3 explorer (`ldpv-v3.html`) are also available as full pages.

### Combination explorer

Fix two analytes and progressively overlay recorded curves as the third changes. Choose individual
recordings or all repeats at a level, and show, hide, remove or reorder the curves. Standard mixture
levels and measured single-analyte levels are supported. Intermediate concentrations remain in Data explorer.

### Results

`results.html` holds the project results (detection, concentration classification, regression
and explainability): only results, without models or their settings. It is generated, not edited by
hand: `ENG/sonuc_sayfasi/build_results.py` in the research workspace reads `sonuclar.json` there and
writes it here, encrypted with StatiCrypt under the same team password as `measurements.html`. The
Experiments & results tab loads it in an iframe; `data/project.json` keeps `experiments` empty, so
no result appears unencrypted on the site.

## Team page

Hours, assignments and threads are entered on the Team page itself. Each member
connects once with a personal GitHub token (classic token, `public_repo` scope; the
Connect dialog links to GitHub's token page with both filled in). The token is kept
in that browser's local storage only and sent only to `api.github.com`; Disconnect
removes it. Fine-grained tokens do not work for outside collaborators, so the
classic token is used. Entries are saved as **public** issues in the dashboard
repository, in the same format as the issue forms in `.github/ISSUE_TEMPLATE/`,
which remain usable directly on GitHub.

On the page: either member can log hours for either member (the Member field;
without it an entry belongs to its author); the "By week" table lists each
member's hours per week and a cell opens that week for editing; saving a week
that is already logged updates that entry; assignments
and threads open in a dialog with their replies, a reply box and close/reopen.

| Form | Label | What the Team page shows |
|---|---|---|
| Weekly hours | `type:hours` | One entry per person per week: hours for WP1–WP6 and a note. The member × package table, per-member totals and weeks logged |
| Assign work | `type:task` | Open assignments (who gave it, to whom, package or task, due week) and the closed count |
| Start a thread | `type:thread` | The five most recently updated threads with reply counts; replies are written in the thread dialog; GitHub e-mails participants |

Counting rules:

- Only issues opened by the accounts in `teams[0].members[].github` count.
- A type label decides the kind; the title prefix (`[Hours]`, `[Task]`, `[Thread]`)
  is used only when no type label is present. Two type labels: not counted.
- One weekly entry per member and week (the member named in the entry, else its
  author): the most recently updated one counts.
  If it is invalid (hours outside 0–60, a repeated field), that week is not
  counted until the entry is saved again.
- Every excluded entry is listed under "not counted" with its reason.
- Hours are logged time, not a measure of all time worked. Closing an
  assignment does not change a task's status in `project.json`.

Reading: the page reads `api.github.com` when Team is first opened, without
credentials (60 requests per hour per network) or with the member's token
(5,000), keeps a complete read for 10 minutes and offers Refresh. A failed, rate-limited or incomplete read (more than 500
issues) shows a notice and no totals.

To enable it on the published site, copy `.github/ISSUE_TEMPLATE/` to the
dashboard repository root with the rest of this folder and create the three
labels there. If a label is missing, new issues may arrive unlabelled; the
title prefixes still identify them.

## Local use and publication

From this directory:

```bash
python -m http.server 8000
```

Open http://localhost:8000/. HTTP is required because the page loads JSON;
double-clicking the HTML through a file URL does not provide that environment.

Publish only this directory's contents to the separate dashboard repository.
GitHub Pages uses the `main` branch, root folder. The private research
repository, source data and unrelated documents are not part of the site.

## Design and validation

**Effectiveness audit (2026-09-29/30).** Three review rounds between two models
on rendered screenshots at 1440, 900 and 390 px removed the static scope tiles,
the duplicate weekly task list, 23 "Not reported" badges, the "06" banner, empty
presentation and literature placeholders and the masthead topic chips; the
Journal became part of Team. Small muted text meets WCAG AA 4.5:1 and reading
text is at least 15 px. The Team page was checked with mocked GitHub responses
(normal, empty, invalid-only, edge cases, incomplete, failed, rate-limited).

The Team 2 revision uses a navy sidebar, a decorative signal motif, violet and
teal accents, colour-coded package timelines, presentation cards and risk
response panels. The header signal is decorative artwork, not measured data.

Bootstrap 5.3.8 and its MIT license are included locally. Fira Sans and Source
Serif 4 are bundled with their SIL Open Font Licenses in `assets/fonts/`.
Earlier design research used [EMBL's guidelines](https://www.embl.org/guidelines/design/)
and [frontend-design guidance](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md);
these are references, not institutional affiliations.

The five-section layout keeps the full masthead on Overview and uses compact
headers on the other pages. Plan groups show live content counts and distinct
colour accents; results and resources sit side by side on wide screens.
Presentation expectations and risk responses use 16 px body text.

Our team appears directly below the project masthead on all five pages. Equal
member cards show names and full departments, side by side on larger screens
and stacked on phones. The band uses a violet-to-teal accent and subtle rings;
team prominence and overflow are checked at 1440, 900, 390 and 320 px.

All five sections are checked in Chrome at desktop, tablet and mobile widths. Checks
cover overflow, fonts, navigation, direct routes, history, planning-week changes,
the midterm gap, presentation links and package links. Static validation checks
unique IDs, panel/route correspondence, local assets, JavaScript syntax, exact
task-plan agreement with Excel and the unchanged downloadable workbook.

Motion uses native CSS alongside the existing Bootstrap tabs: a finite signal
trace and light sweep, brief peak pulses, section entrances, staggered scope
cards, disclosure entrances and pointer hover feedback. Intro effects finish
within four seconds. Effects are disabled for reduced-motion preferences and
printing; content never depends on an observer or animation to become available.


## Saved favorite and former experimental address

The light theme from commit `2885b94` is the selected design, pinned by the
publication tag `favorite-2026-09-24`. Both `index.html` and `experimental.html`
now show that same dashboard, so the previously shared experiment link remains
usable. Team placement and the restrained CSS transitions are retained.

The interactive signal playground, midnight/neon theme, pointer lighting and
card tilt have been removed, together with their experimental CSS and script.
The previous experiment remains in Git history at commit `0d8017e`.
