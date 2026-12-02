<div align="center">

# InfraPulse

**Photo-based defect detection and priority maintenance routing**

A resident photographs a building defect. InfraPulse identifies it, scores how urgent it is,
and places it in the right maintenance queue, with no manual sorting at any stage.

[![Live demo](https://img.shields.io/badge/Live%20demo-infrapulse--d7rs.onrender.com-0D5C63?style=for-the-badge)](https://infrapulse-d7rs.onrender.com)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

Team **Shauryas** · Takneek'26

<br>

<img src="docs/screenshots/01-landing.png" alt="InfraPulse landing page with the sign-in card" width="900">

</div>

> **Note:** the live demo runs on Render's free tier, which sleeps after 15 minutes without
> visitors. The first visit can take around 50 seconds to wake it.

---

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Model performance](#model-performance)
- [How priority is calculated](#how-priority-is-calculated)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Training the model](#training-the-model)
- [API](#api)
- [Project layout](#project-layout)
- [Tests](#tests)
- [Compliance with the problem statement](#compliance-with-the-problem-statement)
- [Known limitations](#known-limitations)
- [Authors](#authors)

---

## Features

| | |
|---|---|
| **Two portals** | Separate sign-in for residents and for maintenance staff |
| **Automatic detection** | A fine-tuned CNN identifies the visible defect from the photograph |
| **Automatic classification** | Each defect is mapped to Structural, Functional or Performance |
| **Priority scoring** | Urgency is computed from visible severity and visible extent |
| **Priority-ordered queues** | Complaints enter the right category queue at the right position |
| **Live status tracking** | Submitted → Assigned → In Progress → Resolved, updating without a reload |
| **Resident history** | Resolved complaints leave the live queue but stay in the resident's history |

**Defect → category routing**

| Defect | Category |
|---|---|
| Spalling | Structural |
| Stagnant water | Functional |
| Cracked tiles | Performance |
| Paint peeling | Performance |

Each staff account sees and acts on **only** its own category's queue.

---

## Screenshots

> Screenshots were captured with sample data.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/02-login.png" alt="Log in page"></td>
    <td width="50%"><img src="docs/screenshots/03-report-defect.png" alt="Report a defect form"></td>
  </tr>
  <tr>
    <td align="center"><b>Log in</b><br>One page for residents and staff</td>
    <td align="center"><b>Report a defect</b><br>The system reads type and urgency from the photo</td>
  </tr>
</table>

**Staff queue**, ordered by priority score with a coloured edge for each priority band:

<img src="docs/screenshots/05-staff-queue.png" alt="Structural staff queue ordered by priority" width="900">

**Resident dashboard**, with queue position and status for every complaint:

<img src="docs/screenshots/04-my-complaints.png" alt="My complaints page" width="900">

**On a phone:**

<img src="docs/screenshots/06-mobile.png" alt="Landing page on a phone" width="260">

---

## How it works

```mermaid
flowchart LR
    A["Resident uploads<br>a photograph"] --> B["CNN detects<br>the defect"]
    B --> C["Mapped to a category<br>Structural · Functional · Performance"]
    C --> D["Priority score from<br>severity and extent"]
    D --> E["Placed in the staff queue<br>in priority order"]
    E --> F["Submitted → Assigned →<br>In Progress → Resolved"]
```

| Stage | Behaviour |
|---|---|
| Register / login | Separate portals for residents and staff |
| Submit | Name, address or location, description, photograph |
| Detect | Our fine-tuned CNN identifies the visible defect |
| Classify | The defect is mapped to Structural / Functional / Performance |
| Prioritise | Score computed from visible severity and visible extent |
| Route | The complaint enters that category's queue, in priority order |
| Track | Submitted → Assigned → In Progress → Resolved |
| Resolve | Leaves the live queue, stays in the resident's history |

---

## Model performance

Evaluated on a held-out test split of 819 images.

| Metric | Result |
|---|---|
| Test accuracy | **98.0%** |
| Macro F1 | **97.9%** |

| Defect | Precision | Recall | F1 | Test images |
|---|---|---|---|---|
| Cracked tiles | 98.3% | 97.8% | 98.1% | 181 |
| Paint peeling | 97.3% | 99.1% | 98.2% | 220 |
| Spalling | 97.0% | 94.2% | 95.6% | 173 |
| Stagnant water | 99.2% | 100% | 99.6% | 245 |

The confusion matrix is in [`model/confusion_matrix.png`](model/confusion_matrix.png) and the
raw scores are in [`model/metrics.json`](model/metrics.json). See
[Known limitations](#known-limitations) for how to read these numbers.

---

## How priority is calculated

```
priority_score = 100 × base_weight × (0.5 × severity + 0.5 × extent)
```

- **severity** (0–1): measured inside the defect region only: local contrast, edge
  density, and how far the region's intensity deviates from the surrounding surface.
- **extent** (0–1): the fraction of the photograph the defect occupies, obtained by
  running **Grad-CAM** on our own trained network and thresholding the resulting heatmap.
  No second model and no extra annotation is required.
- **base_weight**: `cracked_tiles` 1.00, `paint_peeling` 0.75, `spalling` 1.00,
  `stagnant_water` 1.00. Because each category owns a separate queue, a base weight only
  ever affects ordering *within* a category; Performance is the only category with two
  defect types, and the problem statement fixes cracked tiles above paint peeling.

Equal scores are broken by submission time, oldest first.

Every value is computed from the submitted photograph at request time. The formula is
deterministic: the same photograph always produces the same score, and the queue sorts
by exactly this number. `app/ml/priority.py` is the single source of truth.

---

## Getting started

Requires Python 3.10 or newer.

```bash
# 1. install dependencies
pip install -r requirements.txt

# 2. put the trained model in place
#    (produced by InfraPulse_Train.ipynb, see "Training the model" below)
#    model/infrapulse_model.pt

# 3. create the three staff accounts, one per category
python seed_staff.py

# 4. run
uvicorn app.main:app --reload
```

Open <http://127.0.0.1:8000>.

### Accounts

Residents register themselves at `/register`.

Staff accounts are created by `seed_staff.py`:

| Email | Category |
|---|---|
| structural@infrapulse.local | Structural |
| functional@infrapulse.local | Functional |
| performance@infrapulse.local | Performance |

The default password is `staff1234`; override it with the `STAFF_PASSWORD` environment
variable. Change it before any real deployment.

### Deployment

The app ships with a `Dockerfile` and a `render.yaml` for [Render](https://render.com).
See [`DEPLOY.md`](DEPLOY.md) for step-by-step hosting instructions and a Cloudflare Tunnel
fallback.

---

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `INFRAPULSE_MODEL` | `model/infrapulse_model.pt` | Trained checkpoint |
| `INFRAPULSE_DB` | `infrapulse.db` | SQLite database file |
| `INFRAPULSE_UPLOADS` | `uploads` | Submitted photographs |
| `INFRAPULSE_SECRET` | random per start | Session signing key. **Set this in production** |
| `STAFF_PASSWORD` | `staff1234` | Password for seeded staff accounts |

---

## Training the model

`InfraPulse_Train.ipynb` runs in Google Colab and does the whole ML pipeline: assembles the
dataset from public sources, fine-tunes an **ImageNet**-pretrained ResNet18 on the four
defect classes, evaluates it (confusion matrix, precision, recall, F1), and exports
`infrapulse_model.pt`, `metrics.json` and `confusion_matrix.png`.

Drop `infrapulse_model.pt` into `model/` and restart the server.

---

## API

| Endpoint | Purpose |
|---|---|
| `GET /health` | Confirms the model is loaded and serving |
| `GET /api/queue/{category}` | Live queue for a category, in priority order |
| `GET /api/my-complaints` | The signed-in resident's complaints and queue positions |

The portals poll these so queues update on their own as new complaints arrive.

---

## Project layout

```
InfraPulse_Train.ipynb        dataset assembly, training, evaluation (run in Google Colab)
InfraPulse_Presentation.pptx  project presentation
documentation_descon.pdf      the full report: approach, detection logic, priority method,
                              evaluation results, limitations, suggested improvements
DEPLOY.md                     hosting instructions
app/
  main.py                  FastAPI routes: both portals and the JSON API
  db.py                    SQLite schema, queue ordering, status pipeline
  security.py              PBKDF2 password hashing (standard library only)
  ml/
    analyzer.py            model loading, classification, Grad-CAM, severity
    priority.py            the documented priority formula
  templates/               server-rendered pages
  static/style.css         interface styles
model/
  infrapulse_model.pt      the trained checkpoint
  metrics.json             evaluation scores
  confusion_matrix.png     test-set confusion matrix
docs/screenshots/          interface screenshots used in this README
uploads/                   submitted photographs
seed_staff.py              creates the three staff accounts
test_e2e.py                end-to-end test suite
```

---

## Tests

```bash
python test_e2e.py
```

Covers the priority formula, registration and submission, defect → category routing,
queue ordering, automatic placement of new complaints, category isolation between staff,
the forward-only status pipeline, and removal of resolved complaints from the live queue
while retaining them in the resident's history.

---

## Compliance with the problem statement

- **No external AI/ML inference service or API is used for detection or classification.**
  Inference runs inside this application, on CPU, using weights we trained ourselves.
- The only pretrained starting point is **ResNet18 pretrained on ImageNet**, a
  general-purpose dataset, explicitly permitted as a backbone. No checkpoint pretrained on
  defect, crack, stagnant-water or building-damage data is used anywhere.
- Nothing is hardcoded, memorised, or pre-associated with any expected evaluation input.
  Every complaint is analysed live from its uploaded photograph.
- Non-AI supporting libraries (FastAPI, SQLite, Jinja2, OpenCV, Pillow) are used for
  serving, storage, templating and basic image measurement only.

---

## Known limitations

- Training images come from several public datasets with different capture conditions, so
  the model can partly key on source-specific appearance rather than the defect alone.
  Mitigated with region cropping, heavy augmentation and a held-out test split.
- Severity is a visual proxy. It cannot judge structural depth from a single photograph.
- Grad-CAM gives a coarse localisation, so extent is approximate for small thin defects.
- Uploaded photographs are stored on local disk; on an ephemeral host they do not survive
  a restart.

---

## Authors

Saniya, Tanu and Harshita
