# University of Oregon majors: pay × job outcomes

A bubble chart of every University of Oregon bachelor's major, with optional hollow-diamond (`◇`) comparison benchmarks for major degrees not offered at UO (Engineering, Construction Management, and Nursing).

By default, all three dimensions are empirical: **early-career or mid-career median pay** (NY Fed / ACS), **college-level job rate** (`100% − underemployment rate`, NY Fed / O*NET), and **bubble area proportional to UO 2024-25 bachelor's graduates** (IPEDS). You can also switch the horizontal axis to **AI leverage & resilience** or the **editorial score** adapted from @JoshuaBarzon's viral chart.

![Screenshot](screenshot.png)

## Viewing it

Open `index.html` in a browser. It's one self-contained file with no build step or dependencies.

Interactive controls:
- **X-Axis:** Switch between **Degree-job fit** (`100% − underemployment rate`, default), **AI leverage** (systems problem-solving augmentation + physical/human/licensure anchoring, with an explicit AI-era profile tag in every tooltip), and **Editorial** (adapted from @JoshuaBarzon's chart).
- **Pay:** Switch between **Early (22–27)** and **Mid (35–45)** median earnings.
- **Range:** Switch between **Full** and **Zoom cluster** to expand the dense middle/lower earnings band.
- **Color:** Color by **UO School** (with clickable legend pills to isolate a school) or by **Quadrant**.
- **Not offered at UO (`◇`):** Toggle 9 major national degrees not offered at UO (Computer, Chemical, Aerospace, Electrical, Mechanical, Civil, and Industrial Engineering; Construction Services; and Nursing) rendered as uniform hollow diamonds using exact NY Fed data.
- **Layout:** Toggle between **Exact** (true pay on the Y-axis) and **De-clutter** (gentle repulsion clamped inside each major's true quadrant).
- **Search & Table:** Filter bubbles, diamonds, labels, and leader lines by major, school, AI profile, or NY Fed field; hover or click any point (or table row) to pin its details.

To host it on GitHub Pages, go to Settings → Pages and serve from the root of `main`.

## Data

| Field | Source |
|---|---|
| Bubble size | First-major bachelor's completions at UO, July 2024–June 2025. IPEDS Completions survey, via [NCES College Navigator](https://nces.ed.gov/collegenavigator/?id=209551). |
| Pay, degree-job fit, grad-degree % | Median annual earnings for U.S. bachelor's-only holders ages 22–27 (early career) and 35–45 (mid-career), underemployment rate (`job fit = 100% − underemployment`), and share with graduate degree, by broad major field. [NY Fed, *The Labor Market for Recent College Graduates*](https://www.newyorkfed.org/research/college-labor-market), Feb 2026 update (2024 ACS / O*NET). National figures, not UO-specific. |
| AI leverage & resilience | 0–100 index synthesizing analytical/systems problem-solving leverage with AI + physical/clinical/human-in-the-loop anchoring (grounded in Pew Research Center & Eloundou et al. O*NET task-exposure studies), paired with a transparent AI-era profile category per major. |
| Editorial usefulness | Optional 0–100 opinion score adapted from @JoshuaBarzon's chart scale. |
| Major list | [UO Catalog, Undergraduate Programs](https://catalog.uoregon.edu/ug-programs/), 2026-27, plus 9 NY Fed benchmarks not offered at UO (`not_at_uo = 1`). |

**Notes**
- `pay_is_proxy = 1` (marked † on the chart) means the NY Fed has no exact field for that major, so the closest broader field is used.
- Horizontal midlines are the NY Fed all-majors medians: **$58,000** (early career) and **$87,000** (mid-career). Vertical midlines are **60.6%** (all-majors degree-job fit average) or **50** (AI leverage / editorial scales).
- The bubble size key in the upper-left is rendered inside the SVG at true **1:1 scale**.
- New UO majors with no graduates yet (Cybersecurity, Materials Science & Technology, Child Behavioral Health, Popular Music) are drawn as dashed rings.
- Minors aren't included, because neither data source counts them.

The same data is in [`data/majors.csv`](data/majors.csv). The chart reads its own copy from the `RAW` array in `index.html`, so if you edit one, update the other to match.
