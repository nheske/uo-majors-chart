# University of Oregon majors: pay × AI-era usefulness

A bubble chart of every University of Oregon bachelor's major. It plots early-career (ages 22–27) and mid-career (ages 35–45) pay against an editorial "AI-era career usefulness" score, with bubble area proportional to the number of bachelor's degrees UO awarded in 2024-25. The quadrant style is adapted from @JoshuaBarzon's national "College degrees" chart.

![Screenshot](screenshot.png)

## Viewing it

Open `index.html` in a browser. It's one self-contained file with no build step or dependencies.

Interactive controls:
- **Pay:** Switch between **Early career (22–27)** and **Mid-career (35–45)** median earnings.
- **Range:** Switch between **Full range** and **Zoom cluster** to expand the dense middle/lower earnings band.
- **Color:** Color by **UO School** (with clickable legend pills to isolate a school) or by **Quadrant**.
- **Layout:** Toggle between **Exact positions** (true pay on the Y-axis, semi-transparent overlapping bubbles) and **De-clutter** (gentle repulsion clamped inside each major's true quadrant).
- **Search & Table:** Filter bubbles, labels, and leader lines by major, school, or NY Fed field; hover or click any bubble (or table row) to inspect details including graduate-degree share and underemployment rate.

To host it on GitHub Pages, go to Settings → Pages and serve from the root of `main`.

## Data

| Field | Source |
|---|---|
| Bubble size | First-major bachelor's completions at UO, July 2024–June 2025. IPEDS Completions survey, via [NCES College Navigator](https://nces.ed.gov/collegenavigator/?id=209551). |
| Pay, grad-degree %, underemployment % | Median annual earnings for U.S. bachelor's-only holders ages 22–27 (early career) and 35–45 (mid-career), plus share with graduate degree and underemployment rate, by broad major field. [NY Fed, *The Labor Market for Recent College Graduates*](https://www.newyorkfed.org/research/college-labor-market), Feb 2026 update (2024 ACS). These are national figures, not UO-specific. |
| Usefulness | An editorial 0–100 score that covers AI-era prospects. It's an opinion. |
| Major list | [UO Catalog, Undergraduate Programs](https://catalog.uoregon.edu/ug-programs/), 2026-27. |

**Notes**
- `pay_is_proxy = 1` (marked † on the chart) means the NY Fed has no exact field for that major, so the closest broader field is used. For example, Human Physiology uses misc. biological sciences.
- Horizontal midlines are the NY Fed all-majors medians: **$58,000** (early career) and **$87,000** (mid-career). The vertical midline is a usefulness score of 50.
- The bubble size key in the upper-left is rendered inside the SVG at true **1:1 scale**.
- New majors with no graduates yet (Cybersecurity, Materials Science & Technology, Child Behavioral Health, Popular Music) are drawn as dashed rings.
- Minors aren't included, because neither data source counts them.

The same data is in [`data/majors.csv`](data/majors.csv). The chart reads its own copy from the `RAW` array in `index.html`, so if you edit one, update the other to match.
