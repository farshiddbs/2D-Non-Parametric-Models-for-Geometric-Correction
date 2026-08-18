# Geometric Correction of SPOT-5 Imagery with 2D Non-Parametric Models

A Python notebook that builds 2D non-parametric (polynomial) geometric
correction models for a SPOT-5 satellite scene and uses them to
georeference the image. The models relate image space (line, sample) to
ground space (X, Y) using a set of ground control points, without using
any physical sensor parameters.

## What this project does

Non-parametric models correct satellite imagery without knowing anything
about the sensor's physical geometry — no orbit, no focal length, no
attitude angles. Instead, they fit a purely mathematical relationship
between pixel coordinates and ground coordinates from a set of known
points, and use that relationship to remove the geometric distortion
caused by the sensor and platform. The trade-off is accuracy: these
models are cheaper and easier to build than physical (parametric) models,
but they only correct for planimetric shift (there is no relief
displacement term, since elevation is not modeled), so they are better
suited to flat terrain or coarse, thematic-mapping accuracy needs.

This project applies four increasingly refined non-parametric approaches
to the same scene and control points, comparing their accuracy at every
step:

**Global polynomial model** — a single 2D polynomial (up to degree 4,
limited by the number of control points) fitted to the whole image at
once, in both the forward direction (ground → image) and the inverse
direction (image → ground).

**Optimal term selection** — a sequential/greedy search that starts from
an intercept-only model and adds one polynomial term at a time, keeping
only the terms that meaningfully reduce validation RMSE. This avoids
overfitting a full high-degree polynomial to a small number of control
points.

**Point-wise correction** — after fitting the best global polynomial,
the residual error at each control point is used to interpolate a local
correction everywhere else, with two interpolators compared:
- **Inverse Distance Weighting (IDW)** — a distance-weighted average of
  the error vectors at the *k* nearest control points, optionally split
  by coordinate quadrant so nearby points aren't clustered on one side.
- **Multiquadric (MQ)** — a radial-basis-function surface fitted so the
  correction reproduces the control-point errors exactly, then
  interpolates smoothly in between.

**Piecewise (region-based) models** — the image is split into
user-defined, texturally/topographically homogeneous regions, and a
separate low-order polynomial is fitted per region. A boundary-continuity
penalty nudges neighboring region models to agree along their shared
edge, so the mosaic of local models stays continuous across boundaries.

The final step uses the fitted models to **georeference** the image:
the inverse model projects the image corners into ground coordinates to
define the output grid, and the forward model (optionally corrected with
the multiquadric surface) maps every output pixel back into image space
for resampling.

## Input data

- `data/Imag_03.jpg` — the SPOT-5 panchromatic scene (6000 × 6000 px).
- `data/SPOT.txt` — 38 points with image coordinates (line `l`, sample
  `s`) and ground coordinates (X, Y, Z), whitespace-delimited with
  columns `ID l s X Y Z`.

No preprocessing is required beyond having the two files above in the
same directory as the notebook (or updating the paths in the first
cell).

## Running the notebook

```
pip install -r requirements.txt
jupyter notebook geometric_correction.ipynb
```

The notebook is interactive: it opens Matplotlib windows for selecting
control points and for outlining regions, and prompts for polynomial
degree and model direction in the console. It is meant to be run cell by
cell, not with "Run All". A `TkAgg` backend (or another interactive
backend) is required for the GUI cells; a fully headless run would need
those cells adapted to read pre-selected points from disk instead.

Georeferencing the full 6000 × 6000 image is done with an unvectorized,
pixel-by-pixel resampling loop, which can take a while and use a fair
amount of memory. For a quick smoke test, downsample the image and scale
the point coordinates accordingly before running that section.

## Interactive tools

The notebook includes two small custom GUIs built directly on Matplotlib
event handling, used to bring a human in the loop at the two points in
the workflow where judgment matters most: which points to trust as
control points, and which parts of the image behave similarly enough to
share one local model.

**GCP / ICP selection** — the scene is displayed with all 38 known
points overlaid. Hovering highlights the nearest point; double-clicking
promotes it to a ground control point (GCP, shown in green). Any point
left unselected when the window is closed becomes an independent check
point (ICP), used purely for accuracy assessment. Zooming lets you
separate points that sit close together in dense areas.

![GCP/ICP selection](docs/images/gcp_icp_selection.png)

**Region annotation** — for the piecewise approach, the image is shown
again and the user outlines polygonal regions by left-clicking to add
vertices and right-clicking to close a polygon (with snap-to-vertex,
undo, and delete-last support). Each region gets its own local
polynomial model.

![Region annotation](docs/images/region_annotation.png)

## Results

Accuracy is tracked at every stage with RMSE computed separately on GCPs
(used to fit the model) and ICPs (held out, used only to check it), and
visualized as error vectors — arrows from each point's true location to
its predicted location.

![IDW error vectors, before/after](docs/images/idw_error_vectors.png)

Refining the global polynomial with optimal term selection reduces
overfitting risk on a small control-point set. Point-wise correction
(IDW or multiquadric) then removes most of the remaining structured
error by borrowing information from nearby control points, typically
lowering total ICP RMSE further. The piecewise, region-based approach
gives each part of the image its own local fit, which pays off most
where the terrain or imaging geometry is not uniform across the scene —
at the cost of needing enough control points in every region to support
its own model.

The final georeferenced output, resampled onto a regular ground grid
from the fitted models:

![Georeferenced output](docs/images/georeferenced_result.png)

## Notebook structure

| Section | Description |
| --- | --- |
| 1. Setup & GCP/ICP selection | Load scene and points, interactive point selection, write `gcp_points.csv` / `icp_points.csv` |
| 2. Core functions | Normalization, design matrix, polynomial fit/evaluate, RMSE, residual plotting |
| 3. Global polynomial model | User-chosen degree and direction, fit and plot |
| 4. Optimal term selection | Greedy term selection against a validation split, fit and plot |
| 5. Point-wise error correction | IDW and multiquadric (MQ) corrections applied to the global model's residuals |
| 6. Piecewise (region-based) models | Interactive region outlining, per-region polynomial fitting with boundary continuity, residual evaluation |
| 7. Georeferencing | Resampling (nearest / bilinear / bicubic) of the raw image onto a ground-coordinate grid |

## Study area

The scene covers a coastal strip in northeastern Iran, along the Caspian
Sea, including agricultural land, a built-up area, and open desert/plain
terrain — a mix that makes the difference between a single global model
and per-region local models easy to see.

## Author

Farshid Dabestani, M.Sc. student in Remote Sensing,
K. N. Toosi University of Technology. [GitHub](https://github.com/farshiddbs)
