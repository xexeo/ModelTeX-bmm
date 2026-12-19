![ModelTeX-bmm](logo.svg)

# ModelTeX-bmm

Business ends, means, influencers, assessments and labelled relationships. Part of [ModelTeX](https://github.com/xexeo/ModelTeX).

**Status:** v0.1.0 — initial implementation, not a full conformance claim.
**Reference:** [BMM 1.3](https://www.omg.org/spec/BMM/1.3).

## Two integrated languages

Use the concise modeling commands, or the underlying TikZ styles (`bmm node`, `bmm edge` and the specific styles defined in the source). Placement is explicit; routing and arrow labels use the shared core.

```latex
\usepackage{modeltex-bmm}
\begin{bmmdiagram}
  \BMMVision[at={(0,0)}]{vision}{Accessible education}
  \BMMGoal[below=12mm of vision]{goal}{Improve retention}
  \BMMObjective[below=12mm of goal]{objective}{Reduce dropout}
  \BMMStrategy[right=18mm of goal]{strategy}{Socratic mentoring}
  \BMMRelation[label pos=e]{goal}{vision}{supports}
  \BMMRelation[label pos=e]{objective}{goal}{quantifies}
  \BMMRelation{strategy}{goal}{supports}
\end{bmmdiagram}
```

## Build and install

Install [base-magic](https://github.com/xexeo/ModelTeX-base) first.
Run `pdflatex modeltex-bmm.ins` to generate the package.
Compile the manual using `pdflatex modeltex-bmm.dtx` or `lualatex modeltex-bmm.dtx`. Run the example from the package root with `pdflatex examples/demo.tex`.

## Scope and roadmap

The diagram syntax is a ModelTeX convention for the BMM metamodel, not an OMG-mandated graphical notation. Semantic multiplicities, relation validation and XMI import remain planned.

## Declaration of AI use

Initial implementation generated with ChatGPT on 19 December 2026; human review pending.

License: LPPL 1.3c or later.
