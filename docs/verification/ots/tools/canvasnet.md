## CanvasNet Verification

This document provides the verification evidence for the `CanvasNet` OTS software item.

### Required Functionality

DemaConsulting.CanvasNet.Tool renders SVG drawings (such as the README banner) to PNG images and
compares images, which `docs/images/render-hero.ps1` uses to draw the README banner and to check
that the committed banner is current.

### Verification Approach

The CI build-docs job runs `dotnet canvasnet --validate --results artifacts/canvasnet-self-validation.trx`
before the first document is compiled, exercising the tool's built-in self-validation suite and recording
the results for ReqStream. The job then runs `pwsh docs/images/render-hero.ps1 -Check`, which draws
`docs/images/hero.svg` with `canvasnet render`, compares the drawing with the committed `hero.png` with
`canvasnet compare` (thresholds `rmse=1` and `diff-ratio=0.001`), and exits 1, failing the build, when the
committed PNG is missing or differs. A passing build therefore shows that the renderer and the comparison work
on the real banner and that the committed banner is current.

### Test Scenarios

#### CanvasNetTool_RenderSvg

**Scenario**: Self-validation renders a drawing to SVG.

**Expected**: A valid SVG is written.

**Requirement coverage**: `Template-OTS-CanvasNet`.

#### CanvasNetTool_RenderPng

**Scenario**: Self-validation renders a drawing to PNG.

**Expected**: A valid PNG image is written.

**Requirement coverage**: `Template-OTS-CanvasNet`.

#### CanvasNetTool_Compare

**Scenario**: Self-validation compares two images against thresholds.

**Expected**: Identical images pass and different images are reported with their differences.

**Requirement coverage**: `Template-OTS-CanvasNet`.
