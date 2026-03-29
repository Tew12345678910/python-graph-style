---
name: professional-graph-style
description: Use when the user wants Python-generated plots styled like Excel, Origin/OriginPro, or publication-grade professional figures. Select a style profile from the user context, then write Matplotlib code with explicit rcParams, palettes, line and marker rules, axis treatment, legend placement, and export settings.
---

# Professional Graph Style

Use this skill when the request is about making Python charts look like Excel, Origin, OriginPro, or a professional publication figure.

## Default stack

- Default to Matplotlib.
- Use pandas only for input shaping.
- Use seaborn only when it materially reduces code, but still override styling explicitly.
- Do not leave raw Matplotlib defaults in the final script.

## Workflow

1. Identify the context:
   - audience: executive/business, lab/technical, or manuscript/publication
   - chart type: line, scatter, line+symbol, bar, histogram, heatmap, or multi-panel
   - data density and number of series
   - output medium: notebook, slide, PDF, manuscript, or print
   - whether error bars, fit lines, minor ticks, or grayscale-friendly output are needed
2. Choose a style profile:
   - `excel_classic`: business slides, dashboards, status reports, stakeholder updates
   - `origin_scientific`: experimental curves, calibration plots, multi-series lab data, line+symbol figures, error bars
   - `publication_clean`: manuscript, thesis, internal report, figure panels
3. Read [style-profiles.md](references/style-profiles.md) and apply its concrete rules.
4. Generate code that:
   - defines the style profile in one place
   - sets figure size, fonts, palette, spines, grid, tick direction, legend, and export defaults explicitly
   - keeps labels and units on axes instead of decorative titles
   - exports vector output (`.svg` or `.pdf`) and a 300 dpi PNG when practical
5. State assumptions briefly when the prompt omits audience, medium, or figure purpose.

## Baseline rules

- Use a white background unless the user explicitly wants another background.
- Avoid 3D, gradients, glossy fills, shadows, and thick black marker outlines unless the user asks for them.
- Prefer horizontal major gridlines only for Excel-like plots.
- Prefer no grid, or a very light grid, for Origin-like and publication plots unless the data are hard to read without it.
- Use direct labels when there are 3 or fewer series and whitespace allows; otherwise use a legend.
- If there are more than 6 series, vary marker shape and line style in addition to color.
- If the user says "like Excel" without specifying era, default to the familiar Office 2013-2022 chart palette and note that assumption.
- If the user says "modern Office", prefer Aptos if installed; otherwise fall back cleanly.

## Chart-type guardrails

- Continuous x and measured y: prefer line or line+symbol.
- Measured points without implied interpolation: prefer scatter.
- Experimental curves with uncertainty: prefer line+symbol plus error bars, or scatter plus fit.
- Discrete categories: prefer bar or dot plot.
- High-cardinality categories: prefer horizontal bars or dot plots, not crowded vertical bars.
- Publication figures: avoid unnecessary titles if the figure will be accompanied by a caption.

## Output shape

Write scripts that separate:

- data loading
- style/profile selection
- plotting
- export

When helpful, expose a `style_profile` parameter so the user can switch between `excel_classic`, `origin_scientific`, and `publication_clean` without rewriting the plot logic.
