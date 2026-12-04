# College majors: pay × job outcomes

Interactive bubble charts of bachelor's majors across four universities — **University of Oregon**, **San Diego State University**, **University of Arizona**, and **Cal Poly San Luis Obispo** — plus a unified 4-university switcher and a 6-metric "usefulness" explorer spinoff for UO.

By default, all three dimensions are empirical: **early-career or mid-career median pay** (NY Fed / ACS), **college-level job rate** (`100% − underemployment rate`, NY Fed / O*NET), and **bubble area proportional to bachelor's graduates** (IPEDS). You can also switch the horizontal axis to **AI leverage & resilience** or the **editorial score** adapted from @JoshuaBarzon's viral chart.

![Screenshot](screenshot.png)

## Pages

Every page is a self-contained HTML file with no build step or external dependencies — open any of them directly in a browser, or host the repo root on GitHub Pages.

| Page | Description | Data CSV |
|---|---|---|
| [`all.html`](all.html) | **4-University Compare** — unified switcher with locked axes, grad-weighted summary stats, and shareable URL params (`?school=`, `x=`, `pay=`, `zoom=`, `color=`, `layout=`, `bench=`, `q=`) | All 4 school CSVs |
| [`index.html`](index.html) | **University of Oregon** — 78 UO bachelor's majors (2024–25 grads) + 9 not-offered-at-UO national benchmarks (`◇`) | [`data/majors.csv`](data/majors.csv) |
| [`sdsu.html`](sdsu.html) | **San Diego State University** — 79 SDSU bachelor's majors (2023–24 grads) + 3 not-offered-at-SDSU benchmarks (`◇`) | [`data/sdsu_majors.csv`](data/sdsu_majors.csv) |
| [`arizona.html`](arizona.html) | **University of Arizona** — 144 UA bachelor's majors (2023–24 grads) | [`data/arizona_majors.csv`](data/arizona_majors.csv) |
| [`calpoly-slo.html`](calpoly-slo.html) | **Cal Poly SLO** — 67 Cal Poly SLO bachelor's majors (2023–24 grads) + 2 not-offered benchmarks (`◇`) | [`data/calpoly_slo_majors.csv`](data/calpoly_slo_majors.csv) |
| [`uo-metrics.html`](uo-metrics.html) | **UO 6-Metric Usefulness Explorer** — compare 6 different X-axis definitions of "usefulness" (Employment rate, Underemployment, Working in field, Skills transferability, Job satisfaction, and Economic mobility vs. HS median) | [`data/uo_metrics.csv`](data/uo_metrics.csv) |

## Interactive controls

- **X-Axis:** Switch between **Degree-job fit** (`100% − underemployment rate`, default), **AI leverage** (systems problem-solving augmentation + physical/human/licensure anchoring, with an AI-era profile tag in every tooltip), and **Editorial** (adapted from @JoshuaBarzon's chart). On `uo-metrics.html`, choose from 6 empirical & research-grounded usefulness metrics.
- **Pay:** Switch between **Early (22–27)** and **Mid (35–45)** median earnings.
- **Range:** Switch between **Full** and **Zoom cluster** to expand the dense middle/lower earnings band.
- **Color:** Color by **School / College** (with clickable legend pills to isolate a college) or by **Quadrant**.
- **Not offered here (`◇`):** Toggle major national degrees not offered at a school (e.g., Engineering, Construction Services, Nursing at UO) rendered as uniform hollow diamonds using exact NY Fed data.
- **Layout:** Toggle between **Exact** (true pay on the Y-axis) and **De-clutter** (gentle repulsion clamped inside each major's true quadrant).
- **Search & Table:** Filter bubbles, diamonds, labels, and leader lines by major, school, AI profile, or NY Fed field; hover or click any point (or table row) to pin its details.

To host it on GitHub Pages, go to Settings → Pages and serve from the root of `main`.

## Data

| Field | Source |
|---|---|
| Bubble size | First-major bachelor's completions by university via IPEDS Completions / NCES College Navigator (2024–25 for UO; 2023–24 for SDSU, Arizona, and Cal Poly SLO). |
| Pay, employment, degree-job fit, grad-degree % | Median annual earnings for U.S. bachelor's-only holders ages 22–27 (early career) and 35–45 (mid-career), unemployment & underemployment rates (`job fit = 100% − underemployment`), and share with graduate degree, by broad major field. [NY Fed, *The Labor Market for Recent College Graduates*](https://www.newyorkfed.org/research/college-labor-market), Feb 2026 update (2024 ACS / O*NET). National figures, not university-specific. |
| AI leverage & resilience | 0–100 index synthesizing analytical/systems problem-solving leverage with AI + physical/clinical/human-in-the-loop anchoring (grounded in Pew Research Center & Eloundou et al. O*NET task-exposure studies), paired with a transparent AI-era profile category per major. |
| Editorial usefulness | Optional 0–100 opinion score adapted from @JoshuaBarzon's chart scale. |
| 6-Metric Explorer (`uo-metrics.html`) | Empirical NY Fed / BLS metrics (Employment rate, Underemployment, Economic mobility lift vs. BLS $48,360 HS median) alongside research-anchored estimates for Working in field (NY Fed Abel & Deitz), Skills transferability (Census / BLS OOH), and Job satisfaction (Federal Reserve SHED / ZipRecruiter). |

**Notes**
- `pay_is_proxy = 1` (marked † on the charts) means the NY Fed has no exact field for that major, so the closest broader field is used.
- Horizontal midlines are the NY Fed all-majors medians: **$58,000** (early career) and **$87,000** (mid-career). Vertical midlines are **60.6%** (all-majors degree-job fit average) or **50** (AI leverage / editorial scales).
- Bubble size keys are rendered inside each SVG at true **1:1 scale**.
- New UO majors with no 2024–25 graduates yet (Cybersecurity, Materials Science & Technology, Child Behavioral Health, Popular Music) are drawn as dashed rings.
- Minors aren't included, because neither data source counts them.
- Each HTML chart reads its own embedded copy of the data from `RAW` (or `UNIS` in `all.html`), synced with the matching CSV in `data/`. If you edit one, update the others to match.
