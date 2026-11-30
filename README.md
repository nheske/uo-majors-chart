# University of Oregon majors: pay × AI-era usefulness

A bubble chart of every University of Oregon bachelor's major. It plots early-career pay against an editorial "AI-era career usefulness" score, and bubble size is the number of bachelor's degrees UO awarded in 2024-25. The quadrant style is adapted from @JoshuaBarzon's national "College degrees" chart.

![Screenshot](screenshot.png)

## Viewing it

Open `index.html` in a browser. It's one self-contained file with no build step or dependencies. Hover a bubble for details, use the search box to find a major, and expand the data table at the bottom.

To host it on GitHub Pages, go to Settings → Pages and serve from the root of `main`.

## Data

| Field | Source |
|---|---|
| Bubble size | First-major bachelor's completions at UO, July 2024–June 2025. IPEDS Completions survey, via [NCES College Navigator](https://nces.ed.gov/collegenavigator/?id=209551). |
| Early-career pay | Median annual earnings for U.S. bachelor's holders ages 22–27, by major field. [NY Fed, *The Labor Market for Recent College Graduates*](https://www.newyorkfed.org/research/college-labor-market), Feb 2026 update (ACS). These are national figures, not UO-specific. |
| Usefulness | An editorial 0–100 score that covers AI-era prospects. It's an opinion. |
| Major list | [UO Catalog, Undergraduate Programs](https://catalog.uoregon.edu/ug-programs/), 2026-27. |

**Notes**
- `pay_is_proxy = 1` (marked † on the chart) means the NY Fed has no exact field for that major, so the closest broader field is used. For example, Human Physiology uses misc. biological sciences.
- The horizontal midline is $58,000, the NY Fed median across all majors. The vertical midline is a usefulness score of 50.
- New majors with no graduates yet (Cybersecurity, Materials Science & Technology, Child Behavioral Health, Popular Music) are drawn as dashed outlines.
- Minors aren't included, because neither data source counts them.

The same data is in [`data/majors.csv`](data/majors.csv). The chart reads its own copy from the `RAW` array in `index.html`, so if you edit one, update the other to match.

## Layout

The bubbles start at their true positions, and a small collision pass then nudges overlapping ones apart. Labels are placed greedily, largest bubble first, and fall back to leader lines when there's no room. This keeps the chart readable but means some bubbles sit a few pixels off their exact values. Hover a bubble to see its exact numbers.
