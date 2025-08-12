# Project Plan

## Goals
- Build a **Grey Structure Home Cost Calculator** for Pakistan.
- Support three plot sizes: **5 Marla**, **10 Marla**, **1 Kanal**.
- Show cost breakdown using **current Pakistani market rates** (materials, labour, fittings, taxes).
- Deliver a **user-friendly UI/UX** with clear results and export (PDF).
- Easy admin panel to **update unit rates** region-wise.

## Steps
1. **Project setup**
   - Create repo (Next.js) and deploy pipeline (Vercel).
   - Install Tailwind CSS and basic UI layout.
   - Add CI (lint, format) and environment config for PKR display.

2. **Data model & admin**
   - Design rate model: item (cement, steel, bricks, sand, labor/sqft, plaster, electrical, plumbing, finishing, paint, windows, doors, misc).
   - Add region & marla-size settings (so marla sqft can be configured per region).
   - Build simple Admin page to update unit rates and contingency %.

3. **Calculator logic**
   - Define input form: select plot size (5, 10, 1 kanal), construction area (built-up sqft), construction standard (basic grey, mid, premium), number of floors, finishing level, location/region.
   - Implement formulas to compute quantities (rough rules) and cost:
     - material_qty = area * material_factor
     - material_cost = sum(material_qty * unit_rate)
     - labour_cost = area * labour_rate
     - services_cost = electrical + plumbing + HVAC estimates
     - overheads = permit + site-prep + contingencies (configurable %)
     - total = material_cost + labour_cost + services_cost + overheads + contractor_margin
   - Make all factors editable by admin.

4. **UI / UX design**
   - Create a clean one-page calculator with:
     - Left: simple input form (big controls, clear labels).
     - Right: live results summary with expandable breakdown.
     - Top: plot-size quick buttons (5 Marla / 10 Marla / 1 Kanal).
     - Result cards: Total Cost (PKR), Cost per sqft, Timeline estimate, Download PDF.
   - Use progressive disclosure: show simple total by default, allow user to open detailed breakdown.
   - Mobile-first, accessible (large touch targets, readable font, contrast).

5. **Results & export**
   - Show a clear itemized table: Materials, Labour, Finishes, Services, Taxes, Contingency, Total.
   - Show visual charts (cost share donut) and timeline estimate.
   - Add “Save estimate” and “Download PDF” features.
   - Add notes explaining assumptions (e.g., marla sqft used, contingency%).

6. **Region & marketplace rate sourcing**
   - Provide two ways to update rates:
     - Manual via Admin panel.
     - Optional: integrate a rates API or CSV upload for bulk updates.
   - Allow the user to choose region (Punjab, Sindh, KPK, Balochistan) to apply region-specific labour/transport differences.

7. **Testing & validation**
   - Unit tests for calculation formulas (edge cases).
   - E2E test for form → results → PDF.
   - Manual review of sample projects (5 marla, 10 marla, 1 kanal) to verify market realism.

8. **Deployment & maintenance**
   - Deploy to Vercel (production) and set up env variables for admin auth and currency formatting.
   - Provide a small admin guide for updating unit rates and assumptions.
   - Schedule periodic rate review (monthly/quarterly).

## Notes
- Currency: **PKR** (show commas and rounding rules).
- Marla size: allow **configurable marla sqft** in settings (different cities use different standards).
- Store API keys / admin credentials in `.env`.
- Make default contingency **5–10%** (configurable).
- Keep UX language simple and local — short sentences and Urdu/English mix if target users prefer.
- Add short tooltips explaining each input (e.g., “Finishing: Basic = plaster + paint, Premium = tiles + high-end fixtures”).
- Accessibility: keyboard navigation, alt text, and readable contrast.
- Export: PDF should include assumptions (unit rates used, date, region).
- Future feature: let users enter custom unit rates for small contractors or upload a site plan to auto-calculate built-up area.

---

## Sample Pakistani Market Rates (Q1 2025 — Punjab/Islamabad)

| Item / Material        | Unit         | Rate (PKR) |
|------------------------|--------------|------------|
| Cement (Ordinary)      | Per bag (50kg) | 1,350      |
| Steel (Sarya)          | Per ton       | 270,000    |
| Bricks (1st Class)     | Per 1,000     | 16,000     |
| Sand (Chenab)          | Per cubic ft  | 70         |
| Sand (Lawrencepur)     | Per cubic ft  | 95         |
| Crush (Margalla)       | Per cubic ft  | 180        |
| Labour (Grey Structure)| Per sqft      | 600        |
| Electric Wiring + Pipes| Per sqft      | 120        |
| Plumbing + Piping      | Per sqft      | 150        |
| Wood Doors (Average)   | Per door      | 28,000     |
| Aluminium Windows      | Per sqft      | 1,500      |
| Paint (Basic)          | Per sqft      | 100        |
| Plaster                 | Per sqft      | 80         |
| Miscellaneous (Nails, Binding wire, Water) | Lump Sum per Marla | 50,000     |
| Contractor Margin      | % of total    | 10%        |
| Contingency            | % of total    | 5–8%       |

> **Note:** Rates vary by city and supplier. This table uses **mid-market estimates**. Admin panel should allow adjusting these values regularly.

---

### Quick Formula Cheatsheet (for Developer)
- `area = (marla_sqft * marla_count)` or user-provided built-up sqft  
- `material_qty = area * material_factor` (per material)  
- `material_cost = Σ(material_qty × unit_rate)`  
- `labour_cost = area × labour_rate_per_sqft`  
- `services_cost = electrical_est + plumbing_est + plumbing_fixtures`  
- `overheads = permit + site_prep + (total_before_contingency × contingency%)`  
- `total_cost = material_cost + labour_cost + services_cost + overheads + contractor_margin`
