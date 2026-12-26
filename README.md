# Dr. Rajeshwar Kulkarni — Academic Portfolio

Personal academic portfolio website for **Dr. Rajeshwar Kulkarni, Ph.D. (IIT Bombay)** — Principal & Professor of Mechanical & Automation Engineering.

Built as a single self-contained HTML file (`index.html`) with inline CSS/JS, GSAP 3.13.0, ScrollTrigger, and Lenis 1.3.27. No build step or package manager required.

## Structure

- `index.html` — Complete portfolio page (styles, markup, and scroll animations)
- `assets/dr-kulkarni-portrait.jpg` — Executive portrait used in the hero and leadership journey sections
- `CREDITS.md` — Attribution for fonts, libraries, and third-party photography
- `LICENSE` — MIT License

## Run Locally

**Direct open:** Double-click `index.html` to open it in a browser.

**Local server:** From this folder, run:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`. An internet connection is needed for Google Fonts, Unsplash photography, and the GSAP/Lenis CDN scripts.

## Sections

- **Navigation** — Minimal `RK` monogram, section links, contact button, and mobile menu overlay
- **Hero & Principal's Desk (`#hero`)** — Layered campus opening, first-person bio, executive portrait, and key facts
- **Institutional Milestones (`#initiatives`)** — Horizontal scroll strip highlighting accreditation, funded labs, industry MoUs, robotics research, and graduate outcomes
- **Four Academic Leadership Pillars (`#pillars`)** — Red scan-line scrub across CAD blueprints paired with Pedagogy, Applied Research, Governance, and Mentorship
- **Credentials & Timeline (`#career`)** — Academic appointments, degrees, key contributions, and CV request action
- **Impact in Numbers (`#colours`)** — Stacked color bands summarizing career benchmarks
- **Research Focus Areas (`#neighbours`)** — Three staggered cards for Smart Manufacturing, Industry–Academia Co-Design, and Engineering Ethics
- **Campus Ecosystem (`#floors`)** — Seven sliced layers connecting curriculum, research, governance, and alumni mentorship
- **Leadership & Academic Journey (`#studio`)** — Stepped timeline visual row
- **Selected Publications, Patents & Boards (`#faq`)** — Expandable accordion of papers, patents, and committee roles
- **Academic & Professional Correspondence (`#contact`)** — Validated enquiry form with academic categories and chamber details
- **Footer (`#footer`)** — Oversized `Kulkarni` wordmark and scholarly profile links

## Before Publishing

- Replace sample institutional details (`Institute of Engineering & Technology`, `principal@iet-ac.in`, sample patent numbers/citations, and placeholder scholarly link anchors) with verified records.
- Host the actual CV PDF and update the `Download CV (PDF)` link in `#career`.
- Connect the correspondence form in `#contact` to a form backend (e.g., Formspree or Netlify Forms), as it currently performs client-side validation only.
