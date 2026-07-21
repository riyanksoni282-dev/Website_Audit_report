# Website_Audit_report
# 🚀 Website Performance Audit Dashboard

A structured **SQL + Excel** system for auditing website performance, accessibility, SEO, and best practices — built around Google Lighthouse–style metrics, with automated scoring, gap analysis, and prioritized improvement recommendations.

---

## 📌 Overview

This project models a full website audit as a relational database (`web_database.txt`) paired with a live, formula-driven Excel workbook (`sql_web_with_formulas.xlsx`). It breaks a single overall website score down into progressively deeper layers — from high-level categories all the way to individual technical factors — so you can pinpoint exactly what's dragging performance down and what to fix first.

## 🧱 Structure

The audit is organized into three levels of increasing granularity:

### Level 1 — Overall Website Score
Top-line scores across the four core categories, each with current, target, minimum-acceptable, and excellent benchmarks:
- Performance
- Accessibility
- Best Practices
- SEO

### Level 2 — Category Breakdowns
Each Level 1 category is expanded into its own table:
| Table | Contents |
|---|---|
| Performance Metrics | Performance Score, FCP, LCP, TBT, Speed Index, CLS |
| Accessibility Score Breakdown | Color & Contrast, Names & Labels, Keyboard Navigation, Structure & Semantics, ARIA & Screen Reader |
| SEO Score Breakdown | Crawlability, On-Page SEO, Structured Data, Technical SEO |
| Best Practices Score Breakdown | Security, Browser Compatibility, Code Quality, Resource Optimization |
| Improvement Priority Table | Ranked list of fixes by estimated score gain and priority |
| Final Dashboard Summary | Rolled-up progress and remaining-work view per section |

### Level 3 — Root-Cause Factor Breakdowns
Each Core Web Vital and score category is decomposed into weighted sub-factors (e.g. LCP → Image Optimization, Server Response Time, Render Blocking Resources, Lazy Loading, CDN & Cache), each with its own weight %, current score, target score, and gap — so the model shows *why* a metric is low, not just *that* it's low.

## 📊 Excel Workbook (`sql_web_with_formulas.xlsx`)

The workbook mirrors the database structure with live formulas:
- `Sheet1` – LCP optimization structure (main table + solution mapping)
- `Sheet2` – Core Web Vitals checklists (Check Point → Solution → Example) for LCP, INP, CLS, FCP
- `Sheet3` – Overall Website Score (pulls category scores via cross-sheet references)
- `Sheet4` – Performance Metrics with gap and improvement-required formulas
- `Sheet5` – Full factor-level breakdown (weight %, current/target score, gap) for FCP, LCP, TBT, Speed Index, and CLS

All gaps, contributions, and progress percentages are calculated automatically — update a `current_score` and the rest of the dashboard recalculates.

## 🗄️ Database Schema (`web_database.txt`)

A SQL script defining the full schema and seed data across 12 tables:
```
overall_website_score
performance_metrics
accessibility_score_breakdown
seo_score_breakdown
best_practices_score_breakdown
improvement_priority_table
final_dashboard_summary
core_web_vitals_factors
accessibility_factors
seo_factors
best_practices_factors
```

## 🛠️ Tech / Concepts Used
- SQL (schema design, seed data, `AUTO_INCREMENT`, weighted scoring models)
- Excel (cross-sheet formulas, gap analysis, contribution & progress calculations)
- Google Lighthouse metrics: FCP, LCP, TBT, Speed Index, CLS
- Weighted scoring & priority ranking methodology

## 📈 Use Cases
- Auditing a live website's performance/SEO/accessibility health
- Building a client-facing reporting dashboard
- Prioritizing dev work by estimated score impact
- Learning how Lighthouse-style scores are computed under the hood

## 📂 Files
| File | Description |
|---|---|
| `web_database.txt` | SQL schema + seed data for all 12 audit tables |
| `sql_web_with_formulas.xlsx` | Live Excel dashboard with formulas |

---

⭐ If you find this useful, consider starring the repo!
