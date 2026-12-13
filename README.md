# CGPA Calculator

**A flexible, privacy-friendly CGPA calculator for university students.** Calculate your projected CGPA using your current academic record, new courses, and retakes — without re-entering your entire transcript.

[![Live calculator](https://img.shields.io/badge/Live-CGPA%20Calculator-222222?style=for-the-badge&logo=github)](https://maloyroyorko.github.io/CGPA-Calculator/)

**Live website:** [maloyroyorko.github.io/CGPA-Calculator](https://maloyroyorko.github.io/CGPA-Calculator/)

## Features

- Current CGPA and GPA credit input
- Dynamically add, edit, and delete new courses and retakes
- Three retake policies: replace old grade, keep highest grade, or count both attempts
- Support for 4.00, 5.00, and 10.00 grading scales
- Numeric grade points and Bangladesh-style or US-style letter grades (4.00 scale)
- Fractional credits, including laboratory courses
- Real-time projected CGPA, upcoming course GPA, total GPA credits, and CGPA change
- Detailed quality-point breakdown and input validation
- Duplicate course-code detection when course codes are entered
- Automatic browser-local saving, reset, and example data
- Print or save results as PDF using the browser
- Minimalist dark interface, responsive layout, and no external application dependencies
- No registration, backend, database, or API key required

## How to use

1. Open the [live calculator](https://maloyroyorko.github.io/CGPA-Calculator/).
2. Enter your current CGPA and the credits already included in that CGPA. New students can enter zero current credits.
3. Select your grading scale and grade-entry mode.
4. Select **Add course** for each new course and enter its credits and expected grade.
5. Select **Add retake** for each previously counted course you plan to repeat. Enter its credits, previous grade, and new grade.
6. Choose your university's retake policy.
7. Review the projected CGPA and result breakdown. Use **Print / Save PDF** to retain a copy.

Course names or codes are optional. Use **Delete** to remove a row.

## Calculation method

CGPA is credit-weighted rather than a simple average of semester GPAs.

```text
Quality points = Credits × Grade point
Current quality points = Current CGPA × Current GPA credits
Projected CGPA = Final quality points / Final GPA credits
```

For a new course, its credits and quality points are added to the current record.

### Retake policies

| Policy | Quality-point adjustment | Additional GPA credits |
| --- | --- | --- |
| Replace old grade | Credits × (New grade − Old grade) | 0 |
| Keep highest grade | Credits × (max(Old grade, New grade) − Old grade) | 0 |
| Count both attempts | Credits × New grade | Retake credits |

Retakes assume identical credit values for old and new attempts, and that the old attempt is already included in the current CGPA and GPA credits.

### Worked example

Suppose a student has a current CGPA of **3.00** over **60 GPA credits**, takes a new 3-credit course with grade point **4.00**, and improves a previously counted 3-credit course from **2.00** to **4.00**.

Using the replacement policy:

```text
Current quality points = 3.00 × 60 = 180
New course points      = 3 × 4.00  = 12
Retake adjustment      = 3 × (4.00 − 2.00) = 6
Final quality points   = 198
Final GPA credits      = 63
Projected CGPA         = 198 / 63 = 3.143 (rounded)
```

## Privacy and offline usage

Calculations run locally in your browser. The calculator does not require an account or transmit entered academic records to a backend. Inputs are saved using browser local storage when available. Use **Reset all** to clear your entries. The downloaded HTML file can be opened without an internet connection; external links require internet access.

## Technology stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Application structure |
| CSS3 | Responsive dark interface |
| Vanilla JavaScript | Calculation engine and interactive controls |
| Web Storage API | Local input persistence |
| GitHub Pages | Static website hosting |

## Run locally

Download `index.html` from this repository and open it in a modern web browser. Alternatively:

```bash
git clone https://github.com/Maloyroyorko/CGPA-Calculator.git
cd CGPA-Calculator
```

Open `index.html` in your browser. No build or installation is required.

## Deployment

This project can be hosted on GitHub Pages or any static web host. For GitHub Pages, select **Settings → Pages → Deploy from a branch**, then choose your publishing branch (for example, `main`) and `/ (root)`.

## Important notes

- Use GPA credits, not necessarily earned credits. Failed attempts may be included depending on institutional rules.
- Check your university's official grading scale, retake policy, and rounding rules.
- If your current CGPA is already rounded, projected results are estimates.
- Upcoming course GPA reflects new courses and new retake grades; it may differ from your university's official semester GPA.
- This calculator is an academic planning tool, not an official transcript or university-certified result.

## Feedback

Report bugs or suggest improvements through the [GitHub Issues page](https://github.com/Maloyroyorko/CGPA-Calculator/issues).

---

<div align="center">

### Designed & Developed by

# Maloy Roy Orko

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Maloy%20Roy%20Orko-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/maloyroyorko/)
[![GitHub](https://img.shields.io/badge/GitHub-Maloyroyorko-181717?style=for-the-badge&logo=github)](https://github.com/Maloyroyorko)

[LinkedIn](https://www.linkedin.com/in/maloyroyorko/) · [GitHub](https://github.com/Maloyroyorko)

</div>
