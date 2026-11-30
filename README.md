# PulseBoard — responsive product analytics dashboard

A polished React + TypeScript dashboard concept for a SaaS product. Built with reusable components, responsive CSS, typed sample data, accessible labels, and working client-side interactions.

## Features
- Responsive sidebar navigation and mobile drawer
- Revenue KPI cards and period switcher (7 / 30 / 90 days)
- CSS-based revenue visualization and traffic-source breakdown
- Searchable, filterable recent-orders table
- Export currently filtered orders to CSV
- Empty state, status feedback, and responsive layouts
- No backend or API key required; all demo data is local and clearly illustrative

## Run locally
Node.js 20.19+ or 22.12+ recommended.

```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## Tech stack
React 19 · TypeScript · Vite · Lucide icons · CSS Grid/Flexbox

## Project structure
```text
src/
  App.tsx       # typed dashboard components and interactions
  main.tsx      # application entry point
  styles.css    # responsive design system
```

## Design decisions
The interface uses a restrained SaaS visual language: compact navigation, clear hierarchy, neutral surfaces, one primary accent, chart legends, table density, and mobile-first breakpoints. Chart values and transactions are sample data and must not be represented as real business performance.

## Resume-safe description
Developed a responsive SaaS analytics dashboard using React and TypeScript, featuring KPI cards, interactive date filters, traffic visualizations, searchable transaction tables, status filtering, and CSV export.
