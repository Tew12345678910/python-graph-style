# Style Profiles

## Research basis

### Official facts

- Microsoft says chart styles use theme colors, and Office charts can be saved as reusable templates. The current Office-wide default font is Aptos. The Office document-theme accent colors exposed in Microsoft documentation are `#5B9BD5`, `#ED7D31`, `#A5A5A5`, `#FFC000`, `#4472C4`, and `#70AD47`.
- Origin is template- and theme-driven. It supports graph templates, system themes, group incremental lists for color, line style, and symbol type, broad axis and tick customization, and grayscale preview for publication checks.
- Nature's artwork checklist says page-sized figures should use editable sans-serif text, typically 6-8 pt, with lines preferably around 0.5 pt.
- Matplotlib's modern defaults use a white figure background, a Tableau-derived Category10 color cycle, solid light-grey grids, and DejaVu Sans.

### Inferred visual conventions

- "Excel-like" usually means open top/right frame, horizontal major gridlines only, office palette colors, modest whitespace, and presentation-friendly simplicity.
- "Origin-like" usually means line+symbol plotting, stronger axes, inward ticks, minor ticks, and differentiation by shape and line style as well as color.
- "Professional publication" usually means minimal decoration, controlled line widths, restrained colors, and consistent sizing across panels.

Treat the inferred conventions as the default mimicry target when the user asks for "looks like Excel" or "looks like Origin" rather than "match this exact official theme XML".

## Universal baseline

- White background.
- No drop shadows, bevels, glossy fills, or 3D effects.
- Sentence case for titles and labels unless the user's domain clearly prefers otherwise.
- Units belong on axes.
- Use `tight_layout()` or constrained layout.
- Save a vector version when possible.
- For raster output, default to at least 300 dpi.

## Profile 1: `excel_classic`

### Use when

- audience is business, stakeholder, operations, or finance
- plot is going into a slide deck, dashboard, or status update
- readability matters more than scientific annotation density

### Visual target

- white background
- left and bottom spines only, or very light top/right removal
- horizontal major gridlines only
- gentle office palette
- medium-weight lines, moderate marker size, clean legend

### Fonts

- Preferred: `Aptos`, `Calibri`, `DejaVu Sans`, `Arial`, `sans-serif`
- If the user says "classic Excel", bias toward `Calibri`
- If the user says "modern Office", bias toward `Aptos`

### Recommended palette

Use this Python order for the familiar Excel-like look:

`['#4472C4', '#ED7D31', '#A5A5A5', '#FFC000', '#5B9BD5', '#70AD47']`

This ordering is an inference to match the Excel style most users recognize, while the color set itself comes from Microsoft's documented Office accent colors.

### Geometry and linework

- Figure size: about `7.2 x 4.2 in` for slides, `6.4 x 4.0 in` for reports
- Title: `13-15 pt`, semibold
- Axis labels: `10-11 pt`
- Tick labels: `9-10 pt`
- Legend: `9-10 pt`
- Line width: `1.8-2.2 pt`
- Marker size: `5-6 pt`
- Bar edge: none, or a very thin edge in the same fill color

### Axis and grid rules

- Spine color: `#7F7F7F`, width `0.8 pt`
- Grid: major y-grid only, solid, `#D9D9D9`, width `0.8 pt`
- Tick direction: out
- Minor ticks: off by default
- Tick length: short

### Legend and labels

- Put legend at top, right, or inside unused whitespace
- Use direct labels for 2-3 series if that reduces eye travel
- Avoid over-annotating individual points unless values are central to the story

## Profile 2: `origin_scientific`

### Use when

- user is plotting measured curves, instrument output, kinetics, spectroscopy, calibration, or engineering data
- there are several related series
- error bars, fits, minor ticks, or line+symbol treatment matter

### Visual target

- white background
- stronger axis frame than Excel-like plots
- line+symbol is the default mental model
- series are distinguished by marker shape and line style, not color alone
- denser scientific annotation is acceptable

### Fonts

- Preferred: `Arial`, `Helvetica`, `DejaVu Sans`, `sans-serif`
- Keep titles short or omit them when the figure will sit in a paper or report

### Recommended palette

Color choice is less important than shape and line differentiation. A good Python default is:

`['#000000', '#D62728', '#1F77B4', '#2CA02C', '#9467BD', '#8C564B']`

This palette is an inference for an Origin-like scientific look, not an official Origin default.

### Marker and line differentiation

- Marker sequence: `['o', 's', '^', 'D', 'v', 'P', 'X']`
- Add dashed and dash-dot lines once color and marker shape are exhausted
- For more than 4 series, vary both marker and line style

### Geometry and linework

- Figure size: about `6.0 x 4.5 in`
- Title: optional, usually `11-13 pt`
- Axis labels: `10-11 pt`
- Tick labels: `9-10 pt`
- Line width: `1.8-2.4 pt`
- Marker size: `6-8 pt`
- Marker edge width: `0-0.8 pt`
- Error-bar cap size: `3-4 pt`

### Axis and grid rules

- Show all four spines for boxed scientific plots when the density warrants it
- Spine color: near-black, width `1.0-1.2 pt`
- Tick direction: in
- Enable minor ticks by default
- Grid: off by default; if needed, use very light major grid only
- Use scientific notation where appropriate, but keep exponents readable

### Legend and labels

- Legend can sit inside the plot if it does not cover data
- Use concise legend labels
- Preserve room for fit annotations, equation text, or panel labels if needed

## Profile 3: `publication_clean`

### Use when

- output is for a manuscript, thesis, technical report, or reusable report figure
- consistency and print-readiness matter more than software mimicry
- the user asks for "professional" without a business or lab-specific cue

### Visual target

- minimal decoration
- consistent line weights and font sizes
- no heavy grid
- clear hierarchy without dashboard styling

### Fonts

- Preferred: `Arial`, `Helvetica`, `DejaVu Sans`, `sans-serif`
- Final on-page text should generally land around `6-8 pt` after export and placement

### Recommended palette

- Start with a restrained subset of Matplotlib's Category10 or an equally high-contrast palette
- Limit bright saturated colors when the plot has only 2-4 series
- If grayscale or print is likely, use marker and line-style redundancy

### Geometry and linework

- Figure size: fit target publication width, often `3.5 in` single-column or `7.0 in` double-column
- Title: omit when a caption will carry the explanation
- Axis labels: `8-9 pt`
- Tick labels: `7-8 pt`
- Legend: `7-8 pt`
- Axis/spine width: `0.8-1.0 pt`
- Data line width: `0.75-1.25 pt`
- Marker size: `4-6 pt`

### Axis and grid rules

- Prefer left/bottom spines only for simple figures
- Use a boxed frame only when it materially helps dense scientific data
- Grid: none, or very light major grid only in `#E6E6E6`
- Keep tick counts modest and readable
- Align related subplots and share scales when possible

### Export rules

- Save `PDF` or `SVG`
- Also save `PNG` at `300-600 dpi` if the user needs a raster file
- Avoid clipping labels or legends

## Decision rules

- If the audience is business or presentation-first, choose `excel_classic`.
- If the data are experimental, multi-series, or uncertainty-heavy, choose `origin_scientific`.
- If the user asks for "professional" with no strong Excel or Origin cue, choose `publication_clean`.
- If the user asks for "Excel style" and "publication quality" together, use Excel colors with publication line weights and reduced grid.
- If the user asks for "Origin style" but the chart is a simple bar chart, keep the stronger axes and scientific restraint, but do not force line+symbol conventions onto the wrong chart type.

## Python implementation pattern

Every generated script should, at minimum, do these things explicitly:

1. Define a style profile dictionary.
2. Update `matplotlib.rcParams`.
3. Set the color cycle with `cycler`.
4. Apply spine visibility and widths intentionally.
5. Apply grid settings intentionally.
6. Apply tick direction, size, and minor tick behavior intentionally.
7. Set legend frame, location, and font size intentionally.
8. Save the figure with explicit file format and DPI.

Recommended output structure:

```python
STYLE_PROFILES = {
    "excel_classic": {...},
    "origin_scientific": {...},
    "publication_clean": {...},
}

def apply_style(profile_name="publication_clean"):
    profile = STYLE_PROFILES[profile_name]
    plt.rcParams.update(profile["rc"])
    return profile
```

If the user provides a sample image, bias toward matching that image over these defaults.

## Sources

- [Microsoft Support: New Office theme](https://support.microsoft.com/en-us/office/new-office-theme-e7bbfe02-d1fb-4c4d-b3b7-6a47f0cefd3f)
- [Microsoft Support: Change the color or style of a chart in Office](https://support.microsoft.com/en-us/office/change-the-color-or-style-of-a-chart-in-office-f4db3f23-f5a1-4b30-abb3-62e8c2c33d9b)
- [Microsoft Support: Change the layout or style of a chart](https://support.microsoft.com/en-us/office/change-the-layout-or-style-of-a-chart-a346e438-d22a-4540-aa87-bce9feb719cf)
- [Microsoft Support: Format elements of a chart](https://support.microsoft.com/en-us/office/format-elements-of-a-chart-b6c787d5-f90a-41d2-a901-9d3ed9f0dbf0)
- [Microsoft Learn: Use Office document themes in your PowerPoint add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/powerpoint/use-document-themes-in-your-powerpoint-add-ins)
- [Microsoft Open Specifications: ST_Style notes for Office chart styles](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-oe376/77f6e402-d885-4a4a-b6d4-5ce455ee1f50)
- [Origin Help: Line+Symbol Graph](https://www.originlab.com/doc/en/Origin-Help/LineSym-Graph)
- [Origin Help: Graph Axes](https://www.originlab.com/doc/Origin-Help/GraphAxes)
- [Origin Help: Color Manager](https://www.originlab.com/doc/Origin-Help/Color-Manager)
- [Origin Help: Customizing Data Plot Colors](https://www.originlab.com/doc/zh/Origin-Help/Customize-PlotColor)
- [Origin tutorial: Scatter Plot of Decay and Recovery Curves](https://www.originlab.com/doc/en/Tutorials/Customize-Grouped-Scatter)
- [Nature manuscript checklist artwork guidance](https://www.nature.com/documents/nature_3d_ms_checklist.pdf)
- [Matplotlib documentation: Changes to the default style](https://matplotlib.org/stable/users/prev_whats_new/dflt_style_changes.html)
