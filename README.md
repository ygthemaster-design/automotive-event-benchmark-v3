# Automotive Event Benchmark V3

A speaker-led comparative study of 12 automotive design, technology, interior and experience events attended across 2025–2026.

This project documents how the events position themselves, what each format does particularly well, where the experience loses value, and what organisers can improve in future editions. It combines structured scoring with qualitative observations gathered from the perspective of a speaker, moderator and panelist.

> This is not a universal event ranking. It is an independent, subjective benchmark intended to make differences in purpose, format and audience value easier to discuss.

## Live versions

- **[Interactive report](https://ygthemaster-design.github.io/automotive-event-benchmark-v3/)** — reading-first exploration with comparison tools, event profiles and detailed criteria
- **[16:9 presentation](https://ygthemaster-design.github.io/automotive-event-benchmark-v3/presentation.html)** — speaker-led version for live presentations and mobile landscape viewing
- **[GitHub repository](https://github.com/ygthemaster-design/automotive-event-benchmark-v3)**

## Why this project exists

Automotive events are often compared through size, speaker logos, visitor numbers or commercial reach. Those indicators are useful, but they do not fully explain why an event feels valuable—or why people choose to return.

Over 14 months, I participated in 12 automotive-related events in different roles and formats. They ranged from intimate design forums and focused technology summits to international conferences and large exhibitions.

The benchmark was created to answer five practical questions:

1. What is each event actually designed to achieve?
2. Which audience receives the most value from it?
3. What is its most distinctive strength?
4. Where does the attendee or speaker experience lose value?
5. What can organisers learn from one another without copying the same format?

## Intended audience

The report is primarily written for:

- Automotive event organisers and hosts
- Conference programme and content teams
- Speaker and moderator management teams
- Exhibition and experience designers
- Design, UX, HMI, interior and technology community leaders
- Sponsors seeking more credible content integration
- Speakers deciding which events best fit their subject and audience

## Events included

The current benchmark includes:

1. Konzepthaus MobilityDesignConference
2. DVN Shanghai · I
3. EAC Stuttgart
4. DVN Turin
5. Automotive UX/CX
6. Vehicle Interiors Technology Summit
7. UX Camp
8. CAR.HMI Berlin
9. Automotive Interiors Bad Nauheim
10. Automotive Interior Expo
11. DVN Shanghai · II
12. InCabin Europe

The two DVN Shanghai editions are labelled **I** and **II** in the source data until a clearer edition/year naming convention is applied.

## Benchmark framework

Each event is assessed using a 1–5 scale across seven weighted dimensions.

| Dimension | What it examines |
| --- | --- |
| **Content & Knowledge** | Relevance, clarity, originality, technical depth, evidence and practical value |
| **Human & Design Perspective** | User perspective, design maturity, cultural context, assumption-challenging and human factors |
| **Speakers & Audience** | Expertise, diversity, OEM and supplier representation, relevance, seniority and international breadth |
| **Networking & Community** | Conversation quality, access to experts, collaboration potential, community and post-event continuity |
| **Format, Exhibition & Experience** | Agenda, interaction, demos, hands-on value, venue and location |
| **Organisation & Commercial Balance** | Logistics, sponsor relevance, content integrity, digital experience and hospitality |
| **Strategic Value & ROI** | Industry insight, inspiration, time and financial value, visibility, fit and likelihood of returning |

### Scoring scale

- **1 — Weak / low value**
- **2 — Below expectations**
- **3 — Solid / average**
- **4 — Strong**
- **5 — Excellent / high value**

For **Commercial / sales pressure**, a higher score means a healthier balance between commercial visibility and credible content.

The framework contains **45 detailed criteria**. Each criterion has an editable weight, allowing more important signals to contribute more strongly to category and overall scores.

## Quantitative and qualitative evidence

The project combines two kinds of assessment.

### Quantitative layer

- Seven category scores
- Forty-five weighted criteria
- Overall weighted score
- Cross-event heatmap
- Category comparison charts
- Radar comparison against the 12-event average
- Editorial positioning map

### Qualitative layer

- Best-suited audience
- One-line event personality
- Signature strength
- Main weakness or experience gap
- Practices other events can borrow
- Priority improvement for the next edition
- Protect / Improve / Experiment recommendations
- A measurable success signal for organisers

## How to read the report

The report deliberately separates evidence from recommendations.

### Part 1 — Benchmark

The first part establishes the information base:

- Executive summary
- Twelve-event landscape
- Four event archetypes
- Design-to-technology positioning map
- Seven-dimension heatmap
- Category comparisons
- Individual event profiles
- Detailed assessment criteria

### Part 2 — Recommendations

The second part translates observations into action:

- Cross-event findings
- Recommendations by event type
- Practices worth borrowing
- Before / During / After lifecycle guidance
- Next-edition priorities
- Impact and effort estimates
- Organiser playbook

## Four event value models

The report groups events into four broad archetypes. These are interpretive tools rather than fixed industry categories.

### Design salons

Optimised for design leadership, cultural perspective, creative debate and senior community building.

### Focused summits

Optimised for depth inside a clearly defined professional subject or expert circle.

### Industry conferences

Optimised for knowledge exchange, visibility, industry connection and cross-company participation.

### Expo + content

Optimised for product access, ecosystem breadth, commercial discovery and hands-on experience.

Different value models should not be judged by one identical definition of success.

## Recurring observations

Several patterns appeared across the 12 events:

- **Clear positioning matters more than scale.** A precise promise makes audience fit and value easier to recognise.
- **Conversation quality is designed—not accidental.** Breaks alone do not create meaningful networking; time, format and room composition matter.
- **Scale creates reach and fragmentation.** Large exhibitions improve access to products and people while making attention harder to manage.
- **One ritual can define an event.** A designer night, studio visit, vehicle clinic or startup format can be remembered longer than another keynote.
- **The venue is part of the programme.** Accessibility, atmosphere and informal spaces affect perceived value.
- **Commercial visibility must earn attention.** Sponsors add credibility when they contribute evidence, access or demonstrations rather than disguised sales content.

## Organiser playbook

The recommendations converge around seven principles:

1. Define one unmistakable reason to attend.
2. Be precise about who the event is for.
3. Curate contribution—not only speaker reputation.
4. Design conversations as deliberately as presentations.
5. Create one memorable signature experience.
6. Protect editorial credibility.
7. Give the community a reason to continue after the event.

## Project formats

### Interactive report

The root site is designed for reading and exploration. It includes:

- Sticky chapter navigation
- Interactive event tabs
- Positioning-map tooltips
- Sortable benchmark heatmap
- Category comparison bars
- Event radar charts
- Expandable detailed criteria
- Organiser-focused summaries
- Responsive desktop and mobile layouts
- Reduced-motion support

### 16:9 presentation

The presentation is a fixed **1920 × 1080** stage that scales uniformly to the browser viewport.

Controls:

- **← / →** or **Space** — navigate slides
- **Home / End** — jump to the beginning or end
- **O** — slide overview
- **F** — fullscreen
- **Swipe** — mobile navigation
- **E** — inline editing mode
- **Ctrl/Cmd + S** — save local text edits

For the best mobile experience, view the presentation in landscape orientation.

## Repository structure

```text
.
├── index.html                      # Interactive report
├── automotive-event-data.js       # Structured benchmark data
├── presentation.html              # Fixed 16:9 presentation
├── README.md
├── .nojekyll
└── .github/
    └── workflows/
        └── pages.yml               # GitHub Pages deployment
```

## Run locally

No package installation or build step is required.

Clone the repository:

```bash
git clone https://github.com/ygthemaster-design/automotive-event-benchmark-v3.git
cd automotive-event-benchmark-v3
```

Then open either:

```text
index.html
presentation.html
```

For browser security consistency, you can also serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit:

- http://localhost:8000/
- http://localhost:8000/presentation.html

## Updating the benchmark

The interactive report reads its event information from `automotive-event-data.js`.

When updating the project:

1. Add or revise event facts and category scores.
2. Keep the seven category names consistent.
3. Update qualitative takeaways and recommendations.
4. Review editorial positioning coordinates.
5. Test the interactive report on desktop and mobile.
6. Test the presentation in both 16:9 fullscreen and mobile landscape.
7. Push to `main`; GitHub Actions will redeploy the site automatically.

## Methodology and limitations

This benchmark should be interpreted with the following limitations:

- It represents one participant’s perspective.
- Participation roles differed between events.
- Event size, purpose, audience and commercial model vary significantly.
- Not every event aims to maximise every assessment dimension.
- Some event facts and dates remain incomplete in the source workbook.
- Positioning coordinates and improvement priorities are editorial interpretations, not mathematically calculated scores.
- Overall scores can summarise patterns but should not replace category-level reading.
- Event formats evolve; the report reflects the editions attended during the assessment period.

The benchmark is intended to support constructive conversation—not to declare a universal winner.

## Source and development history

The project began as an Excel assessment matrix documenting event facts, weighted criteria and qualitative notes. It was progressively developed into:

1. A compact HTML benchmark draft
2. An interactive event-tab report
3. A two-part benchmark and recommendation structure
4. An organiser-focused decision tool
5. A motion-enhanced public report
6. A separate 16:9 speaker presentation
7. A GitHub Pages publication

The current V3 keeps the underlying structured assessment while presenting it in formats suited to both asynchronous reading and live speaking.

## Author

**Guang Yang**

Automotive design, experience and event speaker perspective.

This project reflects personal observations gathered through direct participation as a speaker, moderator and panelist.

## Reuse and attribution

No open-source licence is currently included. Please contact the author before reproducing the complete dataset, assessment framework or written recommendations. Links to the public report may be shared freely.
