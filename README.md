# Regular Expression to NFA & DFA Simulator

An interactive, zero-dependency **Compiler Design PBL** workbench that demonstrates the complete lexical-analyzer automaton pipeline:

**Regular Expression → AST / Postfix → ε-NFA (Thompson's Construction) → DFA (Subset Construction) → Minimal DFA (Partition Refinement)**

---

## Features

- **Regex Parser & AST Builder** (`src/regex.js`)
  - Supports literals, union (`|`), concatenation (implicit & explicit `·`), Kleene star (`*`), Kleene plus (`+`), optional (`?`), grouping `(...)`, epsilon (`ε` or `\e`), escaped operators (`\*`, `\+`, `\.`, etc.), and character classes (`[a-z]`, `[0-9]`).
  - Displays explicit concatenation, Shunting-Yard Reverse Polish Notation (Postfix), extracted alphabet $\Sigma$, and an interactive **Parse Tree (AST)** diagram.
  - Reports clear, position-aware syntax errors for invalid expressions.
- **Thompson's Construction (Regex → ε-NFA)** (`src/nfa.js`)
  - Builds the exact NFA with $\varepsilon$-transitions, computes $\varepsilon\text{-closure}(q)$ for every state, and logs every construction step.
- **Subset Construction (ε-NFA → DFA)** (`src/dfa.js`)
  - Computes reachable NFA state subsets $D_0, D_1, \dots$ via $\varepsilon\text{-closure}(\text{move}(T, a))$, logs the full derivation table, and includes a toggle to show or omit the explicit dead/trap state ($\emptyset$).
- **DFA Minimization (Partition Refinement)** (`src/dfa.js`)
  - Minimizes the DFA using Moore/Hopcroft-style equivalence-class partitioning ($\Pi_0 \to \Pi_1 \to \dots$) and displays each refinement step and merged state mapping.
- **Interactive Graph Visualizer** (`src/layout.js`)
  - Layered left-to-right SVG layout with curved parallel edges, self-loops, pan/zoom, draggable nodes, hover state tooltips, Light/Dark themes, and **SVG / PNG / Markdown** export.
- **Step-by-Step String Simulator & Batch Equivalence Tester** (`src/app.js`)
  - Trace any input string (including empty string $\varepsilon$) across **ε-NFA**, **DFA**, or **Minimal DFA** with an animated input tape, Play/Pause, Step Forward/Backward, Auto-Generated sample strings, and multi-string equivalence checking.
- **Automated Verification Suite** (`tests.html`, `src/tests.js`)
  - Verifies parser rules, Thompson state counts, minimization, and exhaustive language equivalence against native JS `RegExp`.

---

## How to Run

No installation, build step, or external server is required:

1. Open [index.html](index.html) directly in any modern browser (Chrome, Edge, Firefox).
2. Or open [tests.html](tests.html) to run the automated unit and equivalence test suite.

---

## Project Structure

```text
NFA_DFA_Simulator/
├── index.html          # Main simulator UI
├── tests.html          # Automated test suite page
├── styles.css          # Responsive light/dark styling & SVG graph styles
├── README.md           # Project documentation
└── src/
    ├── regex.js        # Tokenizer, validator, Shunting-Yard postfix, AST builder
    ├── nfa.js          # Thompson's Construction, ε-closure, NFA step simulator
    ├── dfa.js          # Subset Construction, Partition Minimization, DFA simulator
    ├── layout.js       # Layered graph layout, AST renderer, pan/zoom/drag SVG
    ├── app.js          # UI controller, tables, tape simulation, exports
    └── tests.js        # Unit & property-based equivalence tests
```
