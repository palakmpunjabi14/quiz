# PM Fit Diagnostic Quiz - Interactive MVP

## What this is
An interactive 12-question career assessment quiz for aspiring Product Managers. Built as the MVP prototype for the PM Career Navigation Platform (Case 5). Designed specifically for Persona 2: "The Overwhelmed Explorer."

## Tech stack
- React 18 (loaded from CDN - unpkg.com)
- Babel Standalone (JSX transpilation in-browser)
- Google Fonts (Inter)
- Plain CSS (no frameworks, no Tailwind)
- No build step, no npm, no bundlers
- Opens directly in browser via index.html (needs internet for CDN scripts on first load)

## File structure
- `index.html` - Complete app: HTML shell + React component inline in a `<script type="text/babel">` tag
- `styles.css` - All styling in a separate CSS file

## Design
- Color palette: warm cream background (#f8f6f3), sage green accent (#5a7d6a), warm copper (#c4956a)
- Designed to reduce anxiety for overwhelmed career-switchers
- One question per screen with smooth slide transitions
- Mobile-first, large tap targets, generous whitespace
- Progress bar with dimension label + "X of 12" counter

## The 12 questions
All 12 questions are defined in the `QUESTIONS` array at the top of the React component.

| # | Dimension | Type | Key |
|---|---|---|---|
| Q1 | Professional Identity | Single select | q1_role |
| Q2 | Professional Identity | Multi (exactly 2) | q2_daily_work |
| Q3 | Experience Depth | Single select | q3_experience |
| Q4 | Experience Depth | Multi (any, with "None" logic) | q4_activities |
| Q5 | Motivation | Multi (exactly 2) | q5_why_pm |
| Q6 | Motivation | Single select | q6_excitement |
| Q7 | Natural Strengths | Multi (exactly 2) | q7_strengths |
| Q8 | Natural Strengths | Single select (shows Q7 hints) | q8_gap |
| Q9 | Natural Strengths | Single select | q9_ambiguity |
| Q10 | Target & Timeline | Single select | q10_company |
| Q11 | Target & Timeline | Single select | q11_hours |
| Q12 | Target & Timeline | Single select | q12_timeline |

## Interaction patterns
- **Single-select questions:** Option flashes on click (400ms), then auto-advances to next question
- **Multi-select questions:** Toggle selections. "Continue" button enables only when required count is met. Helper text shows "Pick 2" or "Select all that apply"
- **Q4 "None of these":** Selecting it clears all others. Selecting any other clears "None of these"
- **Q8 strength hints:** Options that were selected as strengths in Q7 show a subtle "your strength" label
- **Back button:** Available on all questions, no data loss
- **Progress bar:** Animated, shows dimension label + question count

## Data structure
All answers stored in a single state object:
```javascript
{
  q1_role: "Software Engineer",
  q2_daily_work: ["Writing code or building systems", "Managing timelines..."],
  q3_experience: "4-6 years",
  q4_activities: ["Led a project from idea to delivery", ...],
  q5_why_pm: ["I want more influence...", "I want to build things..."],
  q6_excitement: "Working closely with engineers on technical solutions",
  q7_strengths: ["Breaking down technical systems...", "Communicating ideas..."],
  q8_gap: "Talking to people and understanding their frustrations",
  q9_ambiguity: "I can handle it if I have some structure and support",
  q10_company: "Large tech (FAANG, Google, Amazon, etc.)",
  q11_hours: "10-15 hours",
  q12_timeline: "3-6 months"
}
```

## Screens flow
1. **Welcome screen** - Title, subtitle, "Let's Begin" button
2. **Questions 1-12** - One per screen with transitions
3. **Loading screen** - "Calculating your results..." spinner (2 seconds)
4. **Fit Card** - Personalised results with verdict, track, gap, timeline, score breakdown
5. **What PM Actually Looks Like** - Reality check screen before action gate
6. **Action Gate** - Personalised writing task based on background cluster (Technical/Analytical/Creative)
7. **Confirmation** - Success message after submission
8. **Personalised Roadmap** - Week-by-week plan unlocked after gate submission

## Scoring engine (Phase 2 - BUILT)
Implemented in the `computeScore()` function. Follows the logic from `../pm_fit_diagnostic.docx`.

### Fit Verdict
- **Product-Readiness** (0-3): from Q4 activity count (0 items=0, 1-2=1, 3-4=2, 5-6=3)
- **Motivation** (0-2): from Q5 push/pull tags (2 pull=2, 1 pull=1-2, 2 push=0)
- **Ambiguity** (0-3): from Q9 (thrive=3, handle=2, prefer plan=1, need processes=0)
- **Total** = Readiness + Motivation + Ambiguity (max 8)
- Strong Fit: 6-8 | Conditional Fit: 3-5 | Explore Further: 0-2

### Sub-type recommendation
Weighted points from Q1 (role), Q2 (daily work), Q6 (excitement), Q7 (strengths) across 4 buckets:
- Consumer PM, Growth PM, Technical PM, Platform PM
- Q6 (aspiration) carries heaviest weight (+3 points)
- If top two sub-types are within 2 points, both shown as options
- If all scores < 3, recommends "Generalist PM - Explore Before Specialising"

### Gap identification
- Gap label from Q8 (least natural skill) mapped to: Technical Depth, Data & Metrics Fluency, User Empathy & Research, Strategic Thinking, Stakeholder Communication
- Severity rated per sub-type: Critical (core to track), Important (relevant but not blocking), Addressable (peripheral)
- Severity matrix defined in GAP_SEVERITY constant

### Timeline estimation
- Base weeks from readiness score (high=10, mid=14, low=20)
- +4 weeks if targeting FAANG/large tech
- Multiplied by hours factor (< 5h=1.5x, 5-10h=1.2x, 10-15h=1x, 15h+=0.8x)
- Timeline warning triggered if user selected "Within 3 months" but estimated timeline > 12 weeks

## Fit Card output
5 sections displayed:
1. **PM Fit** - verdict label (color-coded) + explanation
2. **Recommended Track** - sub-type + company type + description. Secondary type shown if close
3. **Your Biggest Gap** - gap name + severity badge (Critical/Important/Addressable) + contextual message
4. **Estimated Timeline** - week range + hours/week. Warning box if timeline mismatch detected
5. **Score Breakdown** - collapsible section with animated progress bars for each scoring dimension

CTA: "What happens next" button transitions to Reality Check screen

## What PM Actually Looks Like (Reality Check - BUILT)
Implemented in the `RealityCheckScreen` component. Sits between Fit Card and Action Gate.

### Content sections
1. **Three reality stats** - 72% tactical work (Pragmatic Institute), 60-70% dropout rate (Product Focus), mini-CEO myth debunked
2. **A real week as a [sub-type] PM** - 5-day schedule personalised to the user's recommended PM track (Consumer/Growth/Technical/Platform). Shows the unglamorous daily reality.
3. **Who succeeds vs who struggles** - Side-by-side traits. Succeeds: enjoys ambiguity, measures decisions not features, energised by aligning. Struggles: expected authority, wanted to build, confused product interest with PM interest.
4. **CTA** - "Still in? Good. That honesty with yourself is the first PM skill." → "I am ready for my first step"

### Flow
- Fit Card → "What happens next" → Reality Check → "I am ready for my first step" → Action Gate
- Back button returns to Fit Card
- Action Gate back button returns to Reality Check (not Fit Card)

## Action Gate (First Action Gate - BUILT)
Implemented in the `ActionGateScreen` component. Routes users to a personalised writing task based on Q1 role.

### Task routing
- **Technical cluster** (Software Engineer, Project/Program Manager): App Teardown - diagnose a real product problem
- **Analytical cluster** (Data/Business Analyst, Management Consultant, MBA Student): Feature Trade-off - cut one feature, add one, measure success
- **Creative cluster** (Product Designer, Marketing/Growth, Other): User Journey Map - map friction in a real user journey

### Task design
- Each task has 3 structured questions to answer in 200+ words
- Minimum 50 words to submit (word counter shown)
- Contextual tip shown below textarea
- 30-45 minute estimated time
- Badge shows background cluster + estimated time

### Confirmation screen
- Motivational message: "You just did what 60% of aspiring PMs never do - you took action"
- Task completion card with cluster context
- "What this means" section reinforcing action bias
- "Coming soon" teaser for personalised roadmap
- CTA to unlock personalised roadmap

## Personalised Roadmap (BUILT)
Implemented in the `RoadmapScreen` component. Unlocked after First Action Gate submission.

### Roadmap generation
`generateRoadmap()` function assembles a personalised plan from:
- **Gap phase** (Phase 1): Based on Q8 gap - 5 variants (Technical Depth, Data Fluency, User Research, Strategic Thinking, Communication)
- **Sub-type phases** (Phase 2-3): Core skills + portfolio build per PM track (Consumer, Growth, Technical, Platform)
- **Launch phase** (Phase 4): Interview prep + applications, high vs low readiness variant
- **Pacing**: Week ranges calculated from Q11 hours/week (fewer hours = longer phases)

### Content design
- Every task starts with an action verb (Write, Build, Conduct, Analyse, etc.)
- No passive tasks (no "read" or "watch" as the main action)
- Each phase has a milestone gate describing what "done" looks like
- Phase 1 always starts with the user's identified biggest gap

### UI
- Summary bar: track, total weeks, pace
- Accordion phases with numbered timeline dots
- Phase 1 highlighted as current (active dot)
- Tasks show verb in green uppercase + description
- Milestone card at bottom of each phase
- "Start over" button at the end
