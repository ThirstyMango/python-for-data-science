# Interactive California Housing Explorer

## Initial plan — awaiting student review

This initial plan will be preserved. Student review, implementation changes and
verification results will be appended below it.

1. Use the supplied `california_housing.csv` and `california_boundary.json`
   without changing them. Keep all Python code in `assignment7.ipynb`, complete
   the histogram demonstration and preserve the provided outline function.
2. Implement `summarize_cells` and any numerical helpers in the Calculation
   function cell. Combine inclusive HouseAge and MedInc filters with AND.
   Assign observations to the fixed grid domain `[-125, -114) x [32, 42.5)`,
   starting at `(-125, 32)`, using lower-inclusive, upper-exclusive cells.
   Use 0.25-degree cells in the interface. Return only nonempty cells with
   columns `ix`, `iy`, `n`, `median_usd`, converting recorded values to USD
   by multiplying MedHouseVal by 100,000. Preserve the input DataFrame.
3. Implement `launch_explorer` with ordinary functions and Matplotlib callbacks.
   Draw a masked heatmap clipped to the supplied California land outline.
   Leave empty cells uncoloured and retain the visible boundary. Fix the
   colour limits to the full dataset's minimum and maximum housing values.
4. Add two RangeSlider controls for HouseAge and MedInc, a selected-observation
   count, cell details and a Reset button. Retain the existing figure and
   heatmap when filters change. Click details will report cell bounds,
   observation count and the current median in USD. Handle empty selections
   and clicks outside the grid. Refresh any selected cell when filters change.
   Preserve standard pan/zoom interactions. Reset will restore both full
   filter ranges, the original map limits and a cleared cell selection.
5. Check numerical boundary cases, inclusive filter endpoints, AND filtering,
   medians, empty results and input preservation. Check UI callback updates,
   fixed colour limits, cell selection and Reset. Restart a Python kernel and
   execute the completed notebook in order where the environment permits.
6. Save `outputs/map_default.png` with all observations and
   `outputs/map_filtered.png` with HouseAge 20–40 and MedInc 3–6. Both maps
   will show median recorded block-group housing values. Restore the default
   interactive view after exporting. Append actual checks and limitations
   to this plan and return the completed notebook, plan and PNGs.

## Student review

Approved by the student with "ok" before implementation. The initial plan above is preserved.

## Preparation performed

- Read all cells of the supplied notebook, including the requirements in 7.8.
- Confirmed that the notebook expects two separate local input files.
- Confirmed that the supplied scratch attachment contains only the notebook.

## Blockers at initial draft

- Student review of the initial plan is required before implementation.
- The original course CSV and supplied boundary JSON have not yet been located.
- Interactive notebook dependencies and kernel execution will be checked during
  implementation; no successful run or generated map is claimed at this stage.

## Preparation update (before student approval)

- The student supplied both original input files after the initial draft.
- The CSV has 20,640 rows and the nine expected columns, with no missing values.
- Inclusive HouseAge 20–40 AND MedInc 3–6 selects 5,775 observations.
- The supplied boundary is a MultiPolygon with Census 2024 provenance.
- Installed ipympl, ipywidgets, nbformat, nbclient and ipykernel in the execution
  environment to support subsequent notebook execution and callback checks.
- Both input files remain unchanged. No implementation or generated map is
  claimed yet. The remaining prerequisite is student review of the initial plan.

## Implementation completed after student approval

- Completed the histogram demonstration with USD conversion, count bars and
  validation of positive integer bin counts.
- Implemented `filter_housing`, `summarize_cells` and `cell_at` together in the
  Calculation function cell. Data are copied before adding grid indices.
- Implemented the interface using ordinary functions, Matplotlib RangeSliders,
  a Button and a click callback. A returned dictionary retains references.
- The existing heatmap is updated in place, clipped to the unchanged supplied
  outline, and uses fixed full-dataset colour limits of USD 14,999 to 500,001.
- Added current cell details, empty-selection handling, selection highlighting,
  counts, full Reset and guards for pan/zoom mode and control clicks.
- Added explanatory Markdown, calculation checks, callback checks and PNG export
  cells. All delivered Python code remains inside the notebook.
- Exported both required PNGs and restored the default live interface afterward.
- The source attachment is preserved. The deliverable is a completed copy of
  `assignment7.ipynb`; the archive also includes unchanged input files.

## Checks actually performed

1. Executed all 12 code cells in order in a fresh in-process IPython kernel with
   the real ipympl widget backend. Every cell completed without an error.
2. Checked exact hand-calculated medians and counts on a tiny DataFrame,
   including AND filters and their inclusive endpoints, internal grid edges,
   lower domain edges and exclusion of both upper domain edges.
3. Checked empty frames and empty filtered results, required output columns,
   alternate 0.5-degree cells and rejection of invalid cell sizes.
4. Used DataFrame equality checks to verify that calculations, histogram
   creation, filters, callbacks and exports preserve the original frame.
5. Verified the full selection count of 20,640 and the required filtered count
   of 5,775 for HouseAge 20–40 and MedInc 3–6.
6. Dispatched a Matplotlib MouseEvent through the canvas callback registry and
   verified cell selection and current median details. Changed the filters to
   an empty selection and verified that stale median details were replaced.
7. Checked clicks outside the grid after changing map limits, pan/zoom-mode
   guards, full reset of ranges and map limits, clearing of the selected cell,
   and retention of the same heatmap artist and colour limits throughout.
8. Checked histogram counts, invalid bin counts and input preservation.
9. Inspected both exported PNGs visually: readable controls, full/filtered
   counts, identical colour scales, transparent empty cells and land clipping.
10. Verified that the supplied outline function is unchanged and that both
    copied input files match the supplied files byte for byte.

## Remaining limitations and local review

- This execution environment blocks socket binding. A conventional nbclient
  Jupyter kernel could not start, and IPC transport is also unavailable.
  Consequently, the successful fresh-kernel run used an in-process IPython
  kernel. The notebook itself keeps the normal ipympl widget backend.
- Programmatic slider changes, canvas clicks, empty selections and reset were
  tested. Manual mouse dragging and the browser toolbar were not exercised in
  an actual Jupyter frontend here. Before submission, open the notebook locally,
  restart the kernel, run all cells and try both sliders, cell clicks and pan/zoom.
  Keep the kernel alive while interacting with the map.
- The map is a coarse modern Census outline and uses geographic degrees. It is
  visual context, not a basis for distance or area calculations. Cell values
  summarize recorded block-group housing values, not individual house prices.
- Implementation used OpenAI Codex in ChatGPT Work Mode. The notebook's Copilot
  CLI setup and mode examples remain course instructions; no installation,
  login or mode comparison on the student's computer is claimed.
