# Regular Expression to NFA & DFA Simulator

Project-Based Learning (PBL) · Compiler Design · B.Tech CSE

An interactive, zero-dependency Compiler Design workbench that converts any regular expression through the complete lexical-analyzer automaton pipeline: **AST / Postfix → ε-NFA (Thompson's Construction) → DFA (Subset Construction) → Minimal DFA (Partition Refinement)**, with live SVG graph visualization and step-by-step string simulation.

## Team

| Name | Student Code |
| --- | --- |
| [Samriddhi Singh] | [BWU/BTS/24/370] |
| [Aniket Nandi] | [BWU/BTS/24/367] |
| [Soumik Halder] | [BWU/BTS/24/368] |

## The problem

In compiler construction, lexical analyzers convert regular expressions into deterministic finite automata (DFAs) to scan source code in linear time. However, executing backtracking NFAs directly can be inefficient, hand-converting expressions into minimized DFAs is error-prone, and textbooks rarely show every intermediate transition—implicit concatenation insertion, postfix conversion, $\varepsilon$-closures, subset derivations, and equivalence-class splits—together in one interactive view.

**Goal:** build a standalone visual simulator that makes every phase from regex parsing to DFA minimization transparent, verifiable, and interactive directly in the browser.

## Features

| Feature | Algorithm / Technology |
| --- | --- |
| Regex preprocessing & parsing | Lexer + implicit `·` insertion + Shunting-Yard (Postfix) + AST builder |
| Character class & escape support | Range expansion (`[a-z]`, `[0-9]`), `ε` / `\e`, escaped literals (`\*`, `\.`) |
| Regex to $\varepsilon$-NFA | Thompson's Construction with BFS state renumbering & step log |
| $\varepsilon$-NFA to DFA | Subset (Powerset) Construction via $\varepsilon\text{-closure}(\text{move}(T, a))$ |
| DFA minimization | Moore/Hopcroft-style partition refinement ($\Pi_0 \to \Pi_1 \to \dots$) |
| Dead / trap state inspection | Toggleable explicit trap state ($\emptyset$) vs. partial DFA view |
| Interactive graph & AST canvas | Layered SVG layout, curved/self-loop edges, drag nodes, pan & zoom |
| Step-by-step string simulator | Input tape, Play/Pause, Step Forward/Backward, auto-generated samples |
| Multi-string verification | Batch tester + dedicated `tests.html` equivalence suite vs. JS `RegExp` |
| Report & diagram export | One-click SVG, high-DPI PNG, and Markdown transition table export |

## Architecture & pipeline

```mermaid
flowchart TD
    RE["Regular Expression Input"] --> LEX["Tokenizer & Validator<br/>(src/regex.js)"]
    LEX --> SY["Implicit Concat (·) &<br/>Shunting-Yard Postfix"]
    SY --> AST["Parse Tree (AST)"]
    AST --> NFA["Thompson ε-NFA<br/>(src/nfa.js)"]
    NFA --> DFA["Subset Construction DFA<br/>(src/dfa.js)"]
    DFA --> MIN["Partition Refinement<br/>Minimal DFA (src/dfa.js)"]
    AST --> UI["SVG Graph & AST Canvas<br/>(src/layout.js)"]
    NFA --> UI
    DFA --> UI
    MIN --> UI
    UI --> SIM["Step-by-Step Tape Simulator<br/>& SVG/PNG/MD Export (src/app.js)"]
```

Full client-side execution with zero external dependencies or build tools — works directly via `index.html`.

## Supported regex syntax & precedence

| Construct | Syntax | Example | Compiler Handling |
| --- | --- | --- | --- |
| Literal | `a`, `0`, `\.` | `ab` | Basis fragment $q_i \xrightarrow{a} q_j$; implicit `·` inserted between adjacent operands |
| Epsilon | `ε` or `\e` | `a\|ε` | Empty-string transition $q_i \xrightarrow{\varepsilon} q_j$ |
| Union | `\|` | `a\|b` | Parallel $\varepsilon$-branching start & $\varepsilon$-joining accept states |
| Kleene Star | `*` | `(a\|b)*` | Zero or more repetitions with $\varepsilon$-bypass and backward loop |
| Kleene Plus | `+` | `[0-9]+` | One or more repetitions ($\varepsilon$-entry, backward loop, no bypass) |
| Optional | `?` | `(\.[0-9]+)?` | Zero or one occurrence ($\varepsilon$-entry or $\varepsilon$-skip to accept) |
| Grouping | `(...)` | `(0\|1)*01` | Overrides default operator precedence |
| Character Class | `[a-z]`, `[0-9]` | `[a-z]([a-z]\|[0-9])*` | Expands character ranges into union chains `(a\|b\|...)` |
| Escaped Operator | `\*`, `\+`, `\?`, `\\` | `a\+b\*` | Treated as literal symbol rather than regex operator |

**Operator precedence (highest to lowest):** Parentheses `()` → Postfix quantifiers `*`, `+`, `?` → Concatenation `·` (left-associative) → Alternation `|` (left-associative). The alphabet $\Sigma$ is extracted dynamically from all non-$\varepsilon$ literal tokens.

## Algorithm design & invariants

| Stage | Input | Core Rule | Key Invariant / Edge-Case Handling |
| --- | --- | --- | --- |
| **Thompson $\varepsilon$-NFA** | AST | Structural recursion per operator | Concatenation merges `left.accept` with `right.start` so fragments stay compact; states are renumbered in BFS order `q0..q(n-1)` |
| **Subset Construction** | $\varepsilon$-NFA | $D_0 = \varepsilon\text{-closure}(\{q_0\})$, $D' = \varepsilon\text{-closure}(\text{move}(D, a))$ | Each DFA state preserves its exact NFA subset `{q0, ...}` for inspection; missing transitions either route to `∅` (when enabled) or remain partial |
| **Partition Refinement** | DFA | $\Pi_0 = \{F, Q \setminus F\}$, split on $\delta(s, a)$ group signatures | Unreachable states are pruned first; missing transitions in partial DFAs map to a virtual dead state (`-1`) so non-equivalent states never merge |
| **String Simulation** | $\varepsilon$-NFA / DFA / Min-DFA | Stepwise state-set or deterministic state update | Empty string `""` / `ε` is evaluated cleanly; out-of-alphabet symbols transition to $\emptyset$ and reject without crashing |

> **Design note —** All JavaScript modules attach to `window.AutomataSim` using regular `<script>` tags instead of ES module `import`/`export` so users can open `index.html` directly over `file://` without browser CORS restrictions. Likewise, SVG/PNG export inlines computed CSS theme variables directly into the serialized SVG so exported diagrams preserve exact colors outside the app.

## How to run it

1. Download or clone the repository and open `index.html` directly in Chrome, Edge, or Firefox (no server or `npm install` required).
2. Type a regular expression (or click any preset such as `(a|b)*abb`, `[a-z]([a-z]|[0-9])*`, or `[0-9]+(\.[0-9]+)?`) and click **Compile Regex**.
3. Switch between **1. ε-NFA (Thompson)**, **2. DFA (Subset)**, **3. Minimal DFA (Partition)**, and **Parse Tree (AST)** to inspect the graph, 5-tuple, transition table, and derivation steps.
4. Enter a test string (or click **Empty (ε)** / **Auto Samples**) and use **Run All**, **Step ▶**, **◀ Step**, or **Play** to trace transitions across the input tape and diagram.
5. Open the **Batch Test** tab to compare `ε-NFA`, `DFA`, and `Min-DFA` verdicts simultaneously, or open `tests.html` to run the full automated verification suite.

## Repository structure

```text
NFA_DFA_Simulator/
├── index.html          # Main simulator workbench UI & syntax modal
├── tests.html          # Automated unit & equivalence test runner page
├── styles.css          # Light/dark theme variables, layout, SVG & tape styles
├── README.md           # Project documentation (you are here)
└── src/
    ├── regex.js        # Tokenizer, validator, range expander, Shunting-Yard, AST
    ├── nfa.js          # Thompson's Construction, ε-closure & NFA step simulator
    ├── dfa.js          # Subset Construction, partition minimization, DFA simulator
    ├── layout.js       # Layered graph layout, Bezier routing, pan/zoom/drag, AST SVG
    ├── app.js          # UI controller, tables, tape playback, batch test & exports
    └── tests.js        # Parser, structural & JS RegExp equivalence test cases
```

## Verification & test cases

Open `tests.html` (or click **Test Suite** in the top navigation bar) to run all built-in automated checks:

```text
1. Parser: Explicit concat & postfix for (a|b)*abb, [a-c]+, ε vs \e, escaped \* \+ \.
2. Parser Errors: Empty regex, (), trailing/leading |, *a, unmatched (), [z-a], [^a]
3. Structural Checks: (a|b)*abb -> 11 NFA states -> 4 DFA states -> 4 Min-DFA states
4. Minimization Checks: (a|b)*|(a|b)*a* -> 1 minimal state; a*a*a* -> 1 minimal state
5. Trap Toggle: Partial DFA vs Total DFA (with ∅) equivalence on all test strings
6. Exhaustive Equivalence: 9 diverse regexes verified across all strings up to length 5
   comparing ε-NFA === DFA === Min-DFA === native JS RegExp
7. Lexer Float Pattern: [0-9]+(\.[0-9]+)? validated on valid & malformed numeric inputs
```

## Limitations and future scope

- Negated character classes (`[^...]`) are rejected because $\Sigma$ is inferred dynamically from the regex → add an explicit user-defined alphabet mode to support complementation.
- Non-regular features such as backreferences and lookahead are intentionally out of scope → add a **Direct Regex-to-DFA** tab (`firstpos` / `lastpos` / `followpos` on the syntax tree) to compare against Thompson + Subset Construction.
- Single-expression focus → extend into a **Multi-Rule Lexer Generator** that combines multiple named token regexes into a unified DFA with priority/longest-match resolution.

## References

Aho, Lam, Sethi, Ullman — *Compilers: Principles, Techniques, and Tools* (2nd ed., Ch. 3: Lexical Analysis) · Ken Thompson (1968), *Regular Expression Search Algorithm* · Rabin & Scott (1959), *Finite Automata and Their Decision Problems* · John Hopcroft (1971), *An $n \log n$ Algorithm for Minimizing States in a Finite Automaton* · Michael Sipser — *Introduction to the Theory of Computation*.
