# Python Graph Style

This repository defines a reusable styling guideline for AI-generated Python charts that should look closer to Excel, Origin/OriginPro, or other professional publication-style figures.

The main goal is not just "make the chart prettier." It is to help Claude generate plotting scripts that make correct styling decisions based on context:

- business and presentation charts should feel Excel-like
- technical and lab charts should feel Origin-like
- manuscript and report figures should feel publication-ready

The project currently packages that logic as a Claude/Codex skill with source-backed styling references.

## What This Repo Contains

- [SKILL.md](/Users/mathus/Documents/Github-personal/python-graph-style/skills/claude-professional-graph-style/SKILL.md)
  The operational instruction file Claude should follow when asked to generate professional-looking Python graphs.
- [style-profiles.md](/Users/mathus/Documents/Github-personal/python-graph-style/skills/claude-professional-graph-style/references/style-profiles.md)
  The research-backed reference file with style profiles, sizing rules, palette guidance, and decision logic.

## Problem This Solves

Raw Matplotlib output is often technically correct but visually generic. In practice, users usually want one of a few recognizable outcomes:

- charts that resemble Excel for business communication
- charts that resemble Origin/OriginPro for scientific and engineering data
- charts that meet a cleaner publication standard for papers, theses, or reports

These visual targets are similar enough to confuse, but different enough that one generic "professional" style is not sufficient.

This repository gives Claude a structured way to decide:

1. what kind of chart the user actually needs
2. which visual family best matches the use case
3. which concrete Matplotlib settings should be applied

## Design Approach

The guidance separates two things:

- official facts from documentation
- inferred visual conventions that users commonly mean when they say "make it look like Excel" or "make it look like Origin"

That distinction matters because Excel and Origin support many themes, templates, and formatting options. There is no single universal exported style spec that covers all user expectations. Instead, this project combines official documentation with practical visual conventions to produce good default behavior.

## Style Families

### 1. `excel_classic`

Use this when the chart is meant for:

- slide decks
- dashboards
- stakeholder reports
- finance, operations, or business summaries

Typical traits:

- white background
- horizontal major gridlines only
- clean Office-like colors
- moderate line weights
- simple framing
- presentation-first readability

### 2. `origin_scientific`

Use this when the chart is meant for:

- measured experimental curves
- instrument output
- engineering plots
- calibration graphs
- line-plus-symbol scientific figures
- uncertainty-heavy plots with error bars or fit lines

Typical traits:

- stronger axis treatment
- inward ticks
- minor ticks enabled
- line and marker differentiation
- denser information content
- scientific rather than dashboard-like styling

### 3. `publication_clean`

Use this when the chart is meant for:

- manuscripts
- theses
- technical reports
- reusable internal figures
- print-oriented outputs

Typical traits:

- restrained decoration
- tighter control of font sizes
- lighter line weights
- minimal or no grid
- export-friendly and print-friendly composition

## How Claude Should Use This

When Claude receives a plotting request, it should:

1. identify the audience and output medium
2. inspect the chart type and data density
3. decide whether the request is business-like, scientific, or publication-focused
4. choose one of the style profiles
5. generate Python code with explicit styling choices instead of relying on defaults

The skill tells Claude to set these items intentionally:

- `rcParams`
- figure size
- font family and text sizing
- palette and color cycle
- spine visibility and widths
- grid behavior
- tick direction and minor ticks
- marker and line differentiation
- legend placement
- export format and DPI

## Key Rules

The current guidance encourages these defaults:

- use Matplotlib as the primary plotting engine
- keep the background white unless the user asks otherwise
- avoid 3D, glossy effects, shadows, and decorative gradients
- put units on axes
- save vector output when possible
- export raster figures at 300 dpi or higher when needed
- use marker shape and line-style redundancy when many series or grayscale output are likely

It also tells Claude to avoid blindly forcing style conventions onto the wrong chart type. For example:

- an Origin-like request should not force line-plus-symbol logic onto a simple categorical bar chart
- an Excel-like request should not add heavy scientific framing to a stakeholder dashboard plot

## Research Basis

The styling guidance was built from a mix of official sources and professional plotting conventions.

The current reference work draws from:

- Microsoft documentation on chart styles, layout, gridlines, Office theme fonts, and theme colors
- Origin documentation on themes, color lists, axes, graph templates, and grouped plot styling
- Nature artwork guidance for publication-ready figure sizing and line/text expectations
- Matplotlib documentation on defaults and modern plotting behavior

The detailed source list is included in [style-profiles.md](/Users/mathus/Documents/Github-personal/python-graph-style/skills/claude-professional-graph-style/references/style-profiles.md).

## Repository Structure

```text
python-graph-style/
├── README.md
└── skills/
    └── claude-professional-graph-style/
        ├── SKILL.md
        └── references/
            └── style-profiles.md
```

## Example Prompting Pattern

These are the kinds of requests this skill is designed to support:

```text
Generate a Python Matplotlib script for this time-series chart in an Excel-like business style for a slide deck.
```

```text
Create an OriginPro-style line+symbol plot with error bars for four experimental conditions.
```

```text
Make this figure publication-ready for a paper, with restrained styling and SVG/PDF export.
```

Claude should infer the correct style profile from the prompt, and if necessary state any assumptions briefly.

## Expected Output Pattern

The preferred generated Python script structure is:

1. data loading or synthetic example data
2. style profile selection
3. plot creation
4. axis and legend formatting
5. export to `svg` or `pdf`, plus `png` when needed

Where helpful, scripts should expose a parameter such as:

```python
style_profile = "origin_scientific"
```

so the user can switch looks without rewriting the plotting logic.

## Current Status

This repository currently contains the research and skill definition layer.

It does not yet include:

- a Python package of ready-made Matplotlib style dictionaries
- reusable plotting helper functions
- example notebooks
- side-by-side output screenshots

Those are natural next steps if you want to turn this from a guidance repo into a working plotting toolkit.

## Recommended Next Steps

If you want to extend this project, the highest-value additions would be:

1. a `python_graph_style/` module with concrete `STYLE_PROFILES`
2. ready-made helper functions like `apply_style("excel_classic")`
3. example scripts for line, scatter, bar, and multi-panel figures
4. reference screenshots comparing Excel-like, Origin-like, and publication-clean output
5. optional Seaborn wrappers that still preserve explicit styling control

## Summary

This repository gives Claude a practical, research-backed framework for generating Python graphs that look intentionally styled rather than default-rendered. It is designed to help the model choose the right visual language for the situation instead of treating all "professional" charts as the same thing.
