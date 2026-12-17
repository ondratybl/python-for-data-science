# Interactive California Housing Explorer

## Plan

1. Implement `summarize_cells` in the calculation cell. Apply inclusive `HouseAge` and `MedInc` filters together, restrict coordinates to the specified domain, assign rows to lower-inclusive/upper-exclusive 0.25-degree cells from `(-125, 32)`, and return each populated cell's count and median USD value without mutating the source frame.
2. Implement `launch_explorer` in the interface cell using the supplied California outline. Render the cell medians as a clipped heatmap with a fixed full-dataset USD color scale; add age and income range sliders, selected-row status, clickable cell details, and Reset behavior while retaining pan/zoom.
3. Add a notebook code cell that saves the default and `HouseAge 20–40` / `MedInc 3–6` explorer states to the required PNG paths.
4. Verify calculations, filter boundaries, cell edges, input preservation, map clipping, click details, reset behavior, and both snapshot files. Append actual checks and limitations below.

## Implementation summary and verification

- Implemented the fixed-origin, 0.25-degree cell summaries with inclusive AND filters, USD medians, empty-result columns, and no mutation of the input frame.
- Added the clipped California heatmap, fixed full-dataset USD scale, HouseAge and MedInc range sliders, selected-observation status, cell-bound/median details, empty/outside click handling, and Reset.
- Added the notebook snapshot cell and generated `map_default.png` and `map_filtered.png`.
- Verified inclusive filter and grid-edge behavior with synthetic data; checked empty selections and source-frame preservation.
- Exercised populated, empty, and outside clicks; verified filter-driven detail/count updates, pan preservation, fixed color limits, and full reset.
- Validated notebook JSON/schema, compiled the homework cells, executed the full notebook in a fresh kernel, and ran `git diff --check`.
- No known functional limitations. Live interaction is intended for the notebook's existing ipympl widget backend; callbacks were exercised programmatically during verification.
