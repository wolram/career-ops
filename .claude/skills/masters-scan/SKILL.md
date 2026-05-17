---
name: masters-scan
description: Scan and evaluate international Master's/PhD programs for PINNs, Digital Twins, Quant ML, AI SWE, Digital Law
---

# masters-scan -- International Programs Evaluator

## User Profile

- **Background:** Mechanical Engineer with strong math foundation
- **Target Areas:** PINNs, Digital Twins, Quant ML, AI SWE, Digital Law (+ Industrial Engineering)
- **Flexibility:** Open to Industrial Engineering as alternative track

## Scoring System

**6 Indices × 6 Grades = 3 points each (18 total)**

| Grade | Points |
|-------|--------|
| A+ | 3.0 |
| A | 2.7 |
| A- | 2.4 |
| B+ | 2.1 |
| B | 1.8 |
| B- | 1.5 |

**Scale:** 18 = A+, 16.2-17.9 = A, 14.4-16.1 = A-, 12.6-14.3 = B+, 10.8-12.5 = B, <10.8 = B-

---

## Index 1: Bolsa (Scholarship Value)

**What:** Annual stipend/tuition coverage

**Grading:**
- A+ = Full tuition + €2000+/mo stipend
- A = Full tuition + €1500-1999/mo
- A- = Full tuition + €1000-1499/mo
- B+ = Partial tuition + €800-999/mo
- B = Partial tuition + €500-799/mo
- B- = Tuition only, no stipend

---

## Index 2: Reputação (Reputation/Ranking)

**What:** QS/Times Higher Ed ranking + program-specific reputation in target areas

**Grading:**
- A+ = Top 50 global QS, strong in PINNs/DT/Quant
- A = Top 100 global QS, recognized in target area
- A- = Top 250 global QS, some reputation in field
- B+ = Top 500 global QS, emerging in field
- B = Ranked 500+, niche program
- B- = Unranked or very new

---

## Index 3: Alinhamento Perfil (Profile Alignment)

**What:** Fit with PINNs, Digital Twins, Quant ML, AI SWE, Digital Law + mech eng background

**Target Keywords:** physics-informed neural networks, digital twins, scientific ML, scientific computing, machine learning engineering, AI in law, computational mechanics

**Grading:**
- A+ = 3+ target courses explicit in curriculum, strong advisor fit
- A = 2+ target courses, clear advisor/lab match
- A- = 2 target courses or 1 + electives support path
- B+ = 1 target course + electives possible
- B = Related but not direct (e.g., general ML + applied math)
- B- = Marginal fit, requires self-study

---

## Index 4: Idioma (Language)

**What:** Program language match + local language barrier

**Grading:**
- A+ = English-taught, no local language requirement
- A = English-taught, optional local language
- A- = English + local language required (taught on-campus)
- B+ = Primary local language, some English support
- B = Local language only, limited English
- B- = Language barrier significant

---

## Index 5: País (Country)

**What:** Location + cost of living + career ecosystem for target fields

**Tier 1 (A+):** Germany, Netherlands, Sweden, Switzerland (strong AI/ML/law ecosystems, reasonable CoL)
**Tier 2 (A):** Canada, UK, France, Denmark (good programs, higher CoL)
**Tier 3 (A-):** Spain, Portugal, Czech Republic, Poland (cheaper, emerging ecosystems)
**Tier 4 (B+):** Italy, Greece, Turkey (affordable, weaker in AI/SWE)
**Tier 5 (B):** Tier 3 countries with minimal English support
**Tier 6 (B-):** Isolated locations, very limited career pipeline

---

## Index 6: Custo Relativo (Relative Cost)

**What:** Value extraction = (Bolsa Annual - Custo Viva/12) / Bolsa

**Formula:**
- Positive ratio = program pays you to live
- Negative ratio = you pay out of pocket
- Ratio ≥ 0.5 = A+
- Ratio 0.25-0.49 = A
- Ratio 0-0.24 = A-
- Ratio -0.25 to -0.01 = B+
- Ratio -0.5 to -0.26 = B
- Ratio < -0.5 = B-

---

## Modos de Operação

### Mode: `/masters {URL}`

Evaluate single program.

1. Fetch program page (title, country, language, duration, curriculum, fees, scholarship info)
2. Score each 6 indices
3. Generate report with total score + recommendation
4. Add to tracker

**Output:** Report with scores, grades, final letter grade, recommendation

### Mode: `/masters-scan`

Scan major portals for new programs.

Sources to scan:
- MastersPortal.com (filter: PINNs, Digital Twins, ML, AI, Computational)
- FindAMasters.com
- StudyPortals (Master's)
- University direct listings (top 50 by reputation)

1. Collect 5-10 new programs from portals
2. Score each via Index evaluation
3. Rank by total score
4. Generate comparison table
5. Flag top 3 for deep dive

**Output:** Ranked table + top 3 detailed reports

### Mode: `/masters-compare`

Compare multiple programs (user pastes URLs or data).

1. Evaluate all programs via 6 indices
2. Side-by-side comparison table
3. Radar chart (if possible) showing index distribution
4. Final ranking + recommendation

**Output:** Comparison table + individual grades + top choice + rationale

---

## Tracker Format

File: `data/masters-tracker.md`

| # | Date | Program | University | Country | Duration | Bolsa | Rep | Align | Lang | País | Cost-Rel | Score | Grade | Status | Notes |
|---|------|---------|------------|---------|----------|-------|-----|-------|------|-------|----------|-------|-------|--------|-------|

---

## Report Template

```markdown
# {Program Name} -- {University}

**URL:** {link}
**Country:** {país}
**Duration:** {anos}
**Language:** {idioma}
**Application Deadline:** {data}

## Scores

| Index | Grade | Points | Notes |
|-------|-------|--------|-------|
| Bolsa | {A+/A/A-/B+/B/B-} | 3.0 | €{valor}/year |
| Reputação | {grade} | {pts} | QS Rank: {rank} |
| Alinhamento | {grade} | {pts} | Courses: {list} |
| Idioma | {grade} | {pts} | {english/local} |
| País | {grade} | {pts} | {country-tier} |
| Custo-Relativo | {grade} | {pts} | Ratio: {ratio} |

**TOTAL:** {pts}/18 = **{GRADE}**

## Recomendação

{Apply / Consider / Skip} — {rationale}

## Próximos Passos

- [ ] Contact program
- [ ] Gather test scores (GMAT/GRE/IELTS)
- [ ] Reach out to advisors
- [ ] Check visa/funding timelines
```

---

## Workflow

1. User pastes `/masters {URL}` or `/masters-scan`
2. Fetch + parse program details
3. Score via 6 indices
4. Generate report
5. Add to tracker
6. Next: `/masters-compare` to rank against others

Ready to test. Paste a URL or say `/masters-scan` to start.
