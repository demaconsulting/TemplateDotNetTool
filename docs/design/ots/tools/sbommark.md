## SbomMark

This document describes the integration and usage design for the `SbomMark` OTS software item.

### Purpose

SbomMark (`DemaConsulting.SbomMark.MSBuild` and `DemaConsulting.SbomMark.Tool`) is chosen to give the
tool package its software bill of materials (SBOM): a CycloneDX 1.6 and an SPDX 2.3 document that
describe the package, the components it contains, and the files it ships. Consumers of the package
can use them to inventory its dependencies and match them against vulnerability data.

### Features Used

- Generation of the SBOMs during `dotnet pack`, embedded in the package at
  `_manifest/cyclonedx_1.6/manifest.cdx.json` and `_manifest/spdx_2.3/manifest.spdx.json`
- Package verification (`sbommark verify`), which compares every file of the package with the files
  that the SBOM lists
- Conformance checking (`sbommark check --profile ntia-2021`), which evaluates the SBOM against the
  NTIA 2021 minimum elements
- Built-in self-validation suite (`--validate`)

### Integration Pattern

The MSBuild extension is a build-time package reference of the tool project
(`PrivateAssets="all"`), so it never becomes a dependency of the tool package. The tool project sets
no SBOM properties: the identity of the SBOM comes from the nuspec of the package, and its supplier
defaults to the package authors. The tool is multi-targeted, so the package ships one runtime folder
per target framework, and every shipped binary is recorded under the component that brought it. The
project references no sibling projects, so it needs neither bundled assets nor a list of published
projects; a repository derived from this template that adds either configures them in its project
file.

The `sbommark` command is also consumed as a dotnet tool restored from the tool manifest. The CI
build job runs `dotnet sbommark --validate --results artifacts/sbommark-self-validation-{os}.trx`
before the build. After `dotnet pack` it runs `dotnet sbommark verify` and
`dotnet sbommark check --profile ntia-2021` on each package, which fail the build on any finding, and
`dotnet fileassert --results artifacts/fileassert-sbommark-{os}.trx sbommark`, which asserts that the
package contains both SBOMs and stores the results as OTS evidence. Each invocation is a single
process call with no persistent state.
