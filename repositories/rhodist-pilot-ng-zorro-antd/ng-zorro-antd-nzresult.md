---
name: NzResult
repository: rhodist-pilot/ng-zorro-antd
source: components/result/result.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 70.7
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzResult

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzResult
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzResult"]{1.0000, 0.8400, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 1.0000, 0.2000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzIcon, nzTitle, nzSubTitle, nzExtra, nzStatus. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 87912 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 23819 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-result-not-found"] --> c["NzResult"]
  p1["nz-result-server-error"] --> c
  p2["nz-result-unauthorized"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzResult
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzResult: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter.Track: [0.20, 0.52]
    AccordionMountAnimationTest: [0.20, 0.52]
    AccordionMultiTest: [0.20, 0.54]
    AccordionSingleForceMountTest: [0.20, 0.52]
    AccordionSingleTest: [0.20, 0.54]
    AlertDialog: [0.20, 0.32]
    AppDevOverlayErrorBoundary: [0.20, 0.37]
    Bubble: [0.20, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CircularMeter.Track](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-track.md) | @spark-ui/components | React | 71.7 | Both can appear only sometimes, draw a picture and show content, and have an icon. | Only this one has room for content. Not found in either: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Only this one can draw a picture. Not found in this one: what it is for. Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Only this one can draw a picture. Not found in this one: what it is for. Not found in AccordionMultiTest: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Only this one can draw a picture. Not found in this one: what it is for. Not found in AccordionSingleForceMountTest: what it is for and what it is made of. |
| [AccordionSingleTest](../rhodist-pilot-bits-ui/tests-accordionsingletest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Only this one can draw a picture. Not found in this one: what it is for. Not found in AccordionSingleTest: what it is for and what it is made of. |
| [AlertDialog](../rhodist-pilot-bits-ui/docs-alertdialog.md) | docs | Svelte | 59.9 | Both can appear only sometimes and show content. | Only this one can draw a picture. Not found in this one: what it is for. Not found in AlertDialog: what it is for and what it is made of. |
| [AppDevOverlayErrorBoundary](../vercel-next-js/next-appdevoverlayerrorboundary.md) | next | React | 63.1 | Both can appear only sometimes and show content. | Only this one can draw a picture. Not found in this one: what it is for. Not found in AppDevOverlayErrorBoundary: what it is for and what it is made of. |
| [Bubble](../ant-design-x/ant-design-x-bubble.md) | @ant-design/x | React | 68.9 | Both can appear only sometimes and show content. | Only this one can draw a picture. Not found in this one: what it is for. Not found in Bubble: what it is for and what it is made of. |
