![ModelTeX-bmm](logo.svg)

# ModelTeX-bmm

Business ends, means, influencers, assessments and labelled relationships. Part of [ModelTeX](https://github.com/xexeo/ModelTeX).

**Status:** v0.2.0 — visual convention by category, named metamodel relations, SWOT and complete manual; not a full conformance claim.
**Reference:** [OMG BMM 1.1](https://www.omg.org/spec/BMM/1.1).
**Documentation:** [xexeo.github.io/ModelTeX-bmm](https://xexeo.github.io/ModelTeX-bmm/) (also in [Português](https://xexeo.github.io/ModelTeX-bmm/pt/)) · Family hub: [ModelTeX](https://github.com/xexeo/ModelTeX).

## Example

Ends and their relations (`examples/ex-ends.tex`, body between `\begin{document}` and `\end{document}`):

```latex
\begin{bmmdiagram}
  \BMMVision[at={(0,0)}]{vis}{Be the city's favorite pizza place}
  \BMMMission[at={(-5.2,-3)}]{mis}{Serve fresh pizza daily}
  \BMMGoal[at={(5.2,-3)}]{goal}{Customers love us}
  \BMMObjective[at={(5.2,-6)}]{obj}{4.5 stars by 2027}
  \BMMMakesOperative[label pos=sw]{mis}{vis}
  \BMMAmplifies[label pos=se]{goal}{vis}
  \BMMQuantifies{obj}{goal}
\end{bmmdiagram}
```

![Ends and their relations](docs/ex-ends.png)

## Two integrated languages

Use the concise modeling commands (`\BMM...`), or the underlying TikZ styles (`bmm end`, `bmm means`, `bmm directive`, `bmm influencer`, `bmm assessment`, `bmm relationship` and `bmm generalization`). Placement is explicit; routing and arrow labels use the shared core.

## Visual convention

The OMG BMM 1.1 specification defines a UML metamodel and does not mandate a graphical notation. The package fixes one convention, by category:

| Category | Commands | Shape and colour |
| --- | --- | --- |
| End | `\BMMVision`, `\BMMGoal`, `\BMMObjective` | blue rounded rectangle |
| Means (action) | `\BMMMission`, `\BMMStrategy`, `\BMMTactic` | orange rectangle |
| Directive | `\BMMPolicy`, `\BMMRule` | green rectangle |
| Influencer | `\BMMInfluencer` | grey ellipse |
| Assessment | `\BMMAssessment` | yellow diamond |

Each element shows a stereotype such as «Goal» above its name.

## Means and directives

Means, directives, influencer and assessment (`examples/ex-means.tex`):

```latex
\begin{bmmdiagram}
  \BMMInfluencer[at={(0,0)}]{inf}{New competitor opens}
  \BMMAssessment[at={(5.6,0)}]{ass}{Threat to delivery share}
  \BMMStrategy[at={(11.4,0)}]{str}{Faster delivery}
  \BMMTactic[at={(11.4,-3)}]{tac}{Scooter fleet}
  \BMMPolicy[at={(5.6,-3)}]{pol}{Deliver in 30 minutes}
  \BMMRule[at={(5.6,-6)}]{rul}{Free pizza after 45 minutes}
  \BMMImpacts{inf}{ass}  \BMMJudges{ass}{str}
  \BMMImplements{tac}{str}
  \BMMGoverns{pol}{str}
  \BMMDerives{rul}{pol}
\end{bmmdiagram}
```

![Means, directives, influencer and assessment](docs/ex-means.png)

## SWOT

SWOT (`examples/ex-swot.tex`):

```latex
\BMMSwot{Fresh ingredients\\Loyal customers}{Few outlets\\Slow delivery}{Online ordering\\Corporate lunches}{New competitor\\Rising rents}
```

![SWOT table](docs/ex-swot.png)

## Commands

| Command | Purpose |
| --- | --- |
| `\BMMVision`, `\BMMGoal`, `\BMMObjective` | Ends |
| `\BMMMission`, `\BMMStrategy`, `\BMMTactic` | Means (actions) |
| `\BMMPolicy`, `\BMMRule` | Directives |
| `\BMMInfluencer` | Influencer |
| `\BMMAssessment` | Assessment |
| `\BMMMakesOperative{from}{to}` | Mission makes operative Vision |
| `\BMMAmplifies{from}{to}` | Goal amplifies Vision |
| `\BMMQuantifies{from}{to}` | Objective quantifies Goal |
| `\BMMChannels{from}{to}` | Strategy channels efforts towards Goal |
| `\BMMImplements{from}{to}` | Tactic implements Strategy |
| `\BMMComponentOf{from}{to}` | Component of |
| `\BMMGoverns{from}{to}` | Policy governs course of action |
| `\BMMDerives{from}{to}` | Rule derived from Policy |
| `\BMMImpacts{from}{to}` | Influencer has impact in Assessment |
| `\BMMJudges{from}{to}` | Assessment identifies impact on |
| `\BMMRelation{from}{to}{label}` | Generic labelled relation |
| `\BMMGroup{id}{(a)(b)}{title}` | Dashed frame around elements |
| `\BMMSwot{S}{W}{O}{T}` | SWOT table |

Relation commands accept placement options such as `[label pos=e]`.

## Build and install

Install [modeltex-base](https://github.com/xexeo/ModelTeX-base) first.
Run `pdflatex modeltex-bmm.ins` to generate the package.
Compile the manual using `pdflatex modeltex-bmm.dtx` or `lualatex modeltex-bmm.dtx`. Run the example from the package root with `pdflatex examples/demo.tex`.

The package works with pdfLaTeX and LuaLaTeX.

## Scope and roadmap

The diagram syntax is a ModelTeX convention for the BMM metamodel, not an OMG-mandated graphical notation. Semantic multiplicities, relation validation and XMI import remain planned.

## Declaration of AI use

Initial implementation generated with ChatGPT on 19 December 2026; human review pending.

License: LPPL 1.3c or later.
