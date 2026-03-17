# OpportUnity v2 — AI Career Intelligence Platform
### 🏆 Hackathon-Grade Upgrade

---

## 🚀 How to Run

**Zero setup required:**
```
Open index.html in any browser
```

That's it. No npm, no server, no API keys.

---

## 🌟 What's New in v2

### 1. Authentication System
- Full signup / login / logout
- Session persistence (stays logged in on refresh)
- First registered user becomes Admin automatically
- Demo account with pre-filled profile

### 2. Enhanced Profile System
- Skills with proficiency levels: **Beginner / Intermediate / Advanced**
- Structured project entries with description, tech stack, GitHub link
- GitHub + LinkedIn profile links
- GPA, year, college fields

### 3. Advanced AI Features
| Feature | How it works |
|---------|-------------|
| **Semantic Matching** | 3-tier scoring: exact → substring → cluster |
| **Skill Level Boost** | Advanced skills score +5% over Beginner |
| **Project Semantic Scan** | Scans project descriptions for skill keywords |
| **4-Factor Score** | Skill (50%) + Domain (20%) + Project (20%) + Interest (10%) |
| **AI Explanation** | Plain-English "why you match" per opportunity |
| **Skill Gap Analyzer** | Shows exactly what to learn, weighted by frequency |
| **Career Path Predictor** | 6 career paths with fit scores + learning roadmaps |
| **Teammate Matcher** | Complementary skill matching with compatibility score |

### 4. Application Tracker
- Bookmark opportunities
- Track status: Saved → Applied → Interview → Rejected
- Sortable tracker table with deadlines

### 5. AI Chatbot
- Asks about best matches, skills to learn, career paths, deadlines
- Profile-aware responses
- Pattern matching with 5 intent handlers

### 6. Dark Mode + Light Mode
- Full system theme toggle
- Persisted across sessions

### 7. Admin Panel
- Add / delete opportunities (live re-match)
- View all registered users
- User skill counts, project counts, roles

---

## 🎯 Judge Demo Script

### Step 1: Welcome Screen
> Show the hero page with feature highlights

### Step 2: Register / Demo
> Click "Try Demo Account" for instant pre-filled profile

### Step 3: Dashboard
> Show 20 ranked opportunities with AI match scores, explanations, skill tags

### Step 4: Click an Opportunity
> Open drawer → show 4-factor breakdown, "Why You Match", skill gaps

### Step 5: Profile Page
> Show skill proficiency levels, structured projects, domain selection

### Step 6: Analytics
> Charts: type distribution, domain match scores, top skill gaps, profile strength

### Step 7: Career Path
> AI predicts best career path, shows roadmap with have/need skills

### Step 8: AI Chatbot
> Ask: "What skills should I learn?" — gets personalized answer from profile data

### Step 9: Application Tracker
> Bookmark an opp, change status to "Applied", view in tracker

### Step 10: Admin Panel
> Add a custom opportunity live — shows it immediately in matched feed

### Step 11: Dark/Light Toggle
> Toggle theme with ☀️/🌙 button

---

## 📁 Architecture

```
index.html (2,200+ lines, 17 modules)
│
├── MODULE 1  — Data (20 opportunities dataset)
├── MODULE 2  — AI Engine (semantic matching, career paths, teammate compat.)
├── MODULE 3  — Auth Engine (register, login, session, localStorage)
├── MODULE 4  — Storage Helpers
├── MODULE 5  — Shared UI Components (TagsInput, SkillsInput, Toast, Badges)
├── MODULE 6  — OppCard + OppDrawer
├── MODULE 7  — Auth Pages (Login / Register / Demo)
├── MODULE 8  — Profile Page
├── MODULE 9  — Analytics Page (4 charts + skill level distribution)
├── MODULE 10 — Career Path Predictor
├── MODULE 11 — Teammate Finder
├── MODULE 12 — Application Tracker
├── MODULE 13 — AI Chatbot
├── MODULE 14 — Admin Panel
├── MODULE 15 — Dashboard Page
├── MODULE 16 — Welcome/Landing Page
└── MODULE 17 — Root App (state, routing, theme)
```

---

## 🤖 AI Matching Formula

```
Total Score = (Skill Similarity  × 0.50)
            + (Domain Relevance  × 0.20)
            + (Project Relevance × 0.20)
            + (Interest Overlap  × 0.10)

Skill Similarity Tiers:
  1.00 → Exact match (Python == Python)
  0.85 → Substring match (TensorFlow 2.x ⊇ TensorFlow)
  0.75 → Same semantic cluster (Image Classification → Computer Vision)
  +0.05 → Bonus for "Advanced" level skills
```

---

## 💡 Judging Criteria Coverage

| Criteria | What we built |
|----------|--------------|
| **Innovation** | Semantic clustering, career path AI, complementary teammate matching |
| **AI Capability** | 5 distinct AI features with explainability |
| **UI Design** | Premium dark/light SaaS theme, animations, responsive |
| **Practical Usefulness** | Solves real student problem — finding the right opportunity |
| **Code Quality** | 17 well-named modules, clean separation of concerns |
| **Demo-ability** | One-click demo account, all features working immediately |

---

## 🛠️ Tech Stack

- **React 18** (via CDN, Babel standalone — zero build step)
- **Pure CSS** (custom design system, CSS variables, dark/light mode)
- **localStorage** (auth, profiles, bookmarks, applications, theme)
- **No external dependencies** (no Tailwind, no Firebase, no backend needed)

---

*Built for hackathon judges. Open index.html and start exploring.*
