# 📊 Brad Stat Tracker — Personal Analytics & Habit Tracking Platform

A full-stack stat tracking and analytics platform that enables users to log, manage, and analyze structured daily data across fully customizable categories — built for individuals who want deeper insights into their habits, performance, and trends.

> **Live Demo:** [Link not yet active]

> **Recorded Demo:** ![Demo](demo/demo.gif) Coming Soon!

---

## Overview

Brad Stat Tracker allows users to create custom tracking systems across domains such as fitness, sleep, productivity, and finances. Users define their own categories and field types, log daily data, and analyze it through a unified analytics engine.

The platform combines structured data tracking with advanced visualizations, goal monitoring, and AI-powered insights. A built-in planning system integrates daily tasks with tracked behaviors, while export tools and AI visualization generation provide flexibility for deeper analysis and reporting.

---

## Core Features

### Data Tracking & Management
- **Custom Categories** — Create unlimited tracking categories with configurable fields, icons, colors, and grouping
- **Flexible Field Types** — Number, duration, text, dropdown, checkbox, slider, and rating inputs
- **Daily Logging System** — Fast, structured data entry with validation, notes, and date navigation
- **Bulk Import/Export** — CSV and Excel import with duplicate detection; export filtered or full datasets

### Dashboard & Visualizations
- **Interactive Dashboards** — Centralized analytics with modular, configurable widgets
- **Streak Heatmap** — GitHub-style calendar showing consistency and logging intensity
- **Radar / Spider Charts** — Multi-dimensional category comparisons
- **Stream Graphs** — Time-based category trend visualization
- **Correlation Matrix** — Heatmap identifying relationships between tracked variables
- **Goal Progress Rings** — Visual indicators comparing current performance to rolling averages
- **Rolling Averages** — Trend smoothing with moving average overlays
- **Chart Type Switching** — Toggle between bar, line, and area views dynamically

### Planning & Productivity
- **Daily Planning System** — Task tracking with priorities, completion states, and scheduling
- **Recurring Tasks** — Daily, weekly, and monthly recurrence with parent-child relationships
- **Category-Linked Tasks** — Connect tasks directly to tracked categories for integrated workflows
- **Drag-and-Drop Organization** — Reorder tasks and priorities using `@dnd-kit`

---

## AI Capabilities

- **AI Visualization Generator** — Generate custom charts using natural language prompts, rendered via Recharts
- **Smart Field Suggestions** — AI-assisted recommendations when creating new tracking categories
- **Insight Generation** — Automated detection of trends, streak changes, and behavioral patterns
- **Extensible AI Layer** — Designed for future expansion into predictive analytics and recommendation systems

---

## System Architecture

```
├── Frontend (React + Vite + TypeScript)
│ ├── Pages: Dashboard, Daily Log, Categories, Analytics, Todos, Settings
│ ├── Visualizations: Heatmap, Radar, Stream Graph, Correlation Matrix,
│ │ Goal Rings, Rolling Average
│ └── State: React Query (server state), Context APIs (auth, UI state)
│
├── Backend (Lovable Cloud / Supabase)
│ ├── Database: Structured tables with RLS policies
│ │ ├── categories, category_fields, daily_logs
│ │ ├── todos, profiles, settings
│ │ ├── export_history, import_history
│ │ └── feature_flags
│ ├── Edge Functions:
│ │ ├── generate-visualization — AI-driven chart creation
│ │ ├── suggest-fields — AI field recommendations
│ │ └── delete-account — User self-service deletion
│ └── Auth: Email/password with secure data isolation
│
└── AI Layer (Lovable AI Gateway)
├── Visualization generation (Gemini)
└── Insight and recommendation support
```


---


## Analytics & Data

- **Trend Analysis** — Time-based insights across multiple ranges (7d → all-time)
- **Category-Level Metrics** — Completion rates, field statistics, and performance tracking per category
- **Correlation Analysis** — Identify relationships between behaviors and tracked variables
- **Streak & Consistency Tracking** — Monitor engagement patterns and habit formation
- **Goal Benchmarking** — Compare current activity against rolling averages and targets
- **Exportable Analytics** — Generate reports as images or multi-sheet Excel files
- **Structured Data Engine** — Designed for scalable, flexible analytics across arbitrary schemas

---

## Screenshots

### Core Experience

| Dashboard | Daily Log | Category Analytics | Task Planning |
|-----------|-----------|-------------------|----------------|
| ![Dashboard](screenshots/dashboard.png) | ![Log](screenshots/log.png) | ![Analytics](screenshots/analytics.png) | ![Plan](screenshots/plan.png) |

---

### 🤖 AI Features

| AI Visualization Generator | AI Field Suggestions |
|---------------------------|---------------------|
| ![AI 1](screenshots/ai-1.png) | ![AI 2](screenshots/ai-2.png) |

---

### Analytics & Insights

| Heatmap | Radar & Correlation | Trend Analysis |
|---------|--------------------|----------------|
| ![Heatmap](screenshots/heatmap.png) | ![Radar](screenshots/radar.png) | ![Trends](screenshots/trends.png) |

---

## Tech Stack

- **Frontend:** React, TypeScript, Vite  
- **Styling:** Tailwind CSS  
- **State Management:** TanStack React Query  
- **Backend:** Lovable Cloud / Supabase  
- **Database:** PostgreSQL with Row-Level Security  
- **AI Integration:** Gemini (via Lovable AI Gateway)  
- **Visualization:** Recharts  

---

## License

This project is proprietary. All rights reserved.
