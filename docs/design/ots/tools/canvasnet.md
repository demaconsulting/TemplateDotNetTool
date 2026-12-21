## CanvasNet

This document describes the integration and usage design for the `CanvasNet` OTS software item.

### Purpose

CanvasNet (`DemaConsulting.CanvasNet.Tool`) is chosen to draw the pictures of the repository at
authoring time: it renders the SVG source of the README banner (`docs/images/hero.svg`) to the PNG
image that the README shows, and compares a fresh drawing with the committed PNG. The documents of
the repository are compiled by PrintMark, which embeds the CanvasNet drawing library itself, so the
CanvasNet command-line tool is no longer a part of the document pipeline.

### Features Used

- SVG picture rendering to PNG (`canvasnet render`)
- Image comparison with thresholds (`canvasnet compare`)
- Built-in self-validation suite (`--validate`)

### Integration Pattern

CanvasNet is consumed as a dotnet tool restored from the tool manifest. `docs/images/render-hero.ps1`
runs `dotnet canvasnet render` to draw the banner, and `dotnet canvasnet compare` to check that the
committed banner is current. Tool qualification evidence is produced at the start of the build-docs
job, before the first document is compiled, by
`dotnet canvasnet --validate --results artifacts/canvasnet-self-validation.trx`. The same job then runs
`pwsh docs/images/render-hero.ps1 -Check`, which fails the build when the committed `hero.png` is missing
or differs from a fresh drawing of `hero.svg`. Each invocation is a
single process call with no persistent state.
