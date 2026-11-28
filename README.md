# INTEGRAMIND — Design System Accessibility Auditor & Constraint Solver

[![Tests](https://img.shields.io/badge/tests-51%20passed-10B981?style=for-the-badge&logo=node.js&logoColor=white)](tests/runner.html)
[![Compliance](https://img.shields.io/badge/WCAG%202.1-AA%20Compliant-3B82F6?style=for-the-badge)](https://www.w3.org/WAI/WCAG21/quickref/)
[![Dependencies](https://img.shields.io/badge/dependencies-0%20(Pure%20Vanilla%20JS)-8B5CF6?style=for-the-badge)](app.js)
[![License](https://img.shields.io/badge/license-MIT-64748B?style=for-the-badge)](package.json)

> **INTEGRAMIND** is a zero-dependency, in-browser design system token authoring studio, continuous accessibility auditor, and mathematical constraint solver.

Unlike passive linters or post-build CI scripts, INTEGRAMIND operates as a **real-time reactive pipeline**: every token adjustment instantly recalculates contrast ratios across all surface relationships, audits typography and spacing scales, detects violations, updates a live UI component specimen, and calculates mathematically verified fixes using the perceptually uniform **OKLab** color space.

---

## ✨ Key Features

- **⚡ Continuous Reactive Loop**: Live updates across authoring, matrix auditing, and previewing without page reloads.
- **🎨 Mathematical Constraint Solver (OKLab)**: 
  - Automatically adjusts foreground lightness in OKLab space to achieve compliance while preserving perceived hue and chroma.
  - **Multi-surface resolution**: Solves for tokens used simultaneously across multiple backgrounds (e.g., card surfaces and page canvas), or diagnoses conflicts when mathematically unsatisfiable.
- **🛡️ The Token Firewall**: Strict architectural isolation ensuring user-defined tokens are never written to global CSS custom properties, protecting host application styles.
- **📐 Comprehensive Accessibility Auditing**:
  - **Color Contrast**: WCAG 2.1 AA (4.5:1 for body text, 3.0:1 for large text & UI elements).
  - **Perceptual Metrics**: APCA (Advanced Perceptual Contrast Algorithm) Lightness Contrast ($L_c$) scores.
  - **Lookalike Detection**: Flags confusingly close color combinations ($< 1.6:1$).
  - **Typography Audits**: Flags sub-12px font sizes, insufficient line-heights ($< 1.4$), and duplicate scale sizes.
  - **Spacing Audits**: Flags negative spacing values and indistinguishable spacing steps ($\le 1\text{px}$).
- **🧪 51 Automated Unit Tests (100% Pass)**: Native test suite covering color science, audit rules, state invariants, and constraint solving in $< 120\text{ms}$.
- **🚀 Zero Build Step & Zero Dependencies**: Open `index.html` directly in any modern browser.

---

## 🏛️ System Architecture

The application is structured into **7 strictly decoupled layers (L0 to L6)**:

```
               ┌───────────────────────────────────────────────┐
               │              L2 Token State (S)               │
               └───────────────────────┬───────────────────────┘
                                       │
                   ┌───────────────────┴───────────────────┐
                   ▼                                       ▼
      ┌─────────────────────────┐             ┌─────────────────────────┐
      │     L5 Live Preview     │             │    L3 Derived Audit     │
      │ (UI Component Specimen) │             │  (Contrast Matrix & Q)  │
      └─────────────────────────┘             └────────────┬────────────┘
                   ▲                                       ▼
                   │                          ┌─────────────────────────┐
                   │                          │    L4 OKLab Solver      │
                   │                          │  (reachTarget / All)    │
                   │                          └────────────┬────────────┘
                   │                                       │
                   └────────── Accepted Fix ───────────────┘
```

| Layer | Component | Description |
| :---: | :--- | :--- |
| **`L0`** | **Color Science** | Pure mathematical calculations: sRGB conversions, relative luminance, WCAG 2.x contrast, APCA $L_c$, OKLab conversions. |
| **`L1`** | **Audit Rules** | Normative criteria definitions: WCAG 1.4.3, 1.4.11, contrast thresholds ($4.5:1, 3.0:1$), warning margins, lookalike heuristics. |
| **`L2`** | **State Model** | Single source of truth ($S$): Token collections, pair relationships, persistence (`localStorage`), state invariants, reconciliation. |
| **`L3`** | **Derived Projections** | Read-only computed projections: Pair results matrix, issue queue categorization (Color, Typography, Spacing). |
| **`L4`** | **Constraint Solver** | Proposes mathematical fixes: OKLab binary search (`reachTarget`), multi-surface search (`satisfyAll`). |
| **`L5`** | **UI & Render Controller** | DOM rendering: Token editors, contrast matrix grid, issue queue items, token-driven live specimen. |
| **`L6`** | **Import & Export** | Flexible schema normalization, error handling, CSS/JSON/Token/Report generation. |

---

## 🚀 Quick Start

### 1. Run the Web Application
No installation or local server required! Simply clone the repository and open `index.html`:

```bash
git clone https://github.com/kumar-vivek09/Design_Contrast.git
cd Design_Contrast
```
Double-click `index.html` or open it in any modern web browser (Chrome, Edge, Firefox, Safari).

### 2. Run the Automated Test Suite

#### Option A: Terminal (Node.js 18+)
```bash
# Run all 51 automated tests
npm test

# Run tests in watch mode
npm run test:watch

# Run an individual suite
node --test tests/color-science.test.js
node --test tests/audit-rules.test.js
node --test tests/state-and-import.test.js
node --test tests/solver.test.js
```

#### Option B: In-Browser Visual Test Runner
Open [`tests/runner.html`](tests/runner.html) directly in your browser to execute all 51 tests with live visual pass/fail indicators and microsecond execution benchmarks.

---

## 🧪 Test Suite Summary

The automated test suite runs natively on Node.js using `node:test` and `node:assert/strict`:

| Test Suite | File | Tests | Coverage | Status |
| :--- | :--- | :---: | :--- | :---: |
| **Color Science** | [`tests/color-science.test.js`](tests/color-science.test.js) | 17 | Hex parsing, gamma linearization, luminance, WCAG commutativity, APCA polarity, OKLab transforms | **PASS** |
| **Audit Rules** | [`tests/audit-rules.test.js`](tests/audit-rules.test.js) | 13 | WCAG AA thresholds, warning zones, lookalike heuristic, typography & spacing audits | **PASS** |
| **State & Import** | [`tests/state-and-import.test.js`](tests/state-and-import.test.js) | 13 | Hex normalization, empty state, pair reconciliation, unassigned role safety, flexible JSON import | **PASS** |
| **Constraint Solver** | [`tests/solver.test.js`](tests/solver.test.js) | 8 | OKLab lightness binary search, multi-surface simultaneous solving, conflict diagnosis, state immutability | **PASS** |
| **Total** | | **51** | **Full system verification** | **100% PASS** |

---

## 📂 Repository Structure

```
Design_Contrast/
├── index.html                  # Semantic UI scaffold & workspace grid
├── styles.css                  # Design system styling & Token Firewall isolation
├── app.js                      # Core logic engine (L0–L6: math, rules, solver, UI)
├── minimal-test.json           # Sample minimal design system JSON for import verification
├── package.json                # npm test script configuration
├── README.md                   # Project documentation & overview
└── tests/
    ├── color-science.test.js   # Unit tests for Layer 0 (Color Science)
    ├── audit-rules.test.js     # Unit tests for Layer 1 & 3 (Audit Rules & Projections)
    ├── state-and-import.test.js# Unit tests for Layer 2 & 6 (State & Importer)
    ├── solver.test.js          # Unit tests for Layer 4 (Constraint Solver)
    └── runner.html             # Zero-dependency interactive in-browser test runner
```

---

## 📜 Standards & References

- **WCAG 2.1**: [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
  - *Criterion 1.4.3: Contrast (Minimum)* — Level AA (4.5:1 for normal text, 3:1 for large text)
  - *Criterion 1.4.11: Non-text Contrast* — Level AA (3:1 for user interface components and graphical objects)
- **APCA**: [Advanced Perceptual Contrast Algorithm](https://github.com/Myndex/SAPC-APCA) (SAPC 0.0.98G-4g)
- **OKLab**: [A Perceptual Color Space for Computer Graphics](https://bottosson.github.io/posts/oklab/) (Björn Ottosson, 2020)
