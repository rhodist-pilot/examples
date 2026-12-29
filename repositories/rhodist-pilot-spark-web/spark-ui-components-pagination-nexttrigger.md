---
name: Pagination.NextTrigger
repository: rhodist-pilot/spark-web
source: packages/components/src/pagination/PaginationNextTrigger.tsx
framework: React
written or installed: written
owner: none
score: 82.88
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - validated urls
  - visual regression baseline
very similar components:
  - Pagination.FirstPageTrigger
  - Pagination.Item
  - Pagination.LastPageTrigger
  - Pagination.PrevTrigger
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Pagination.NextTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Pagination.NextTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Pagination.NextTrigger"]{1.0000, 1.0000, 0.8333, 0.5625, 0.8000, 0.1667, 0.9167, 0.8819, 1.0000, 0.5000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 31.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: aria-label, ref, children, className, href. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ArrowVerticalRight"] --> c["Pagination.NextTrigger"]
  p1["Icon"] --> c
  p2["IconButton"] --> c
  c --> u0["A11yPagination"]
```

**Components built on Pagination.NextTrigger**

- [A11yPagination](spark-a11ypagination.md)

## Similarity

```mermaid
quadrantChart
    title Pagination.NextTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Pagination.NextTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Pagination.FirstPageTrigger: [0.85, 0.50]
    Pagination.LastPageTrigger: [0.85, 0.50]
    Pagination.PrevTrigger: [0.85, 0.50]
    Pagination.Item: [0.78, 0.52]
    FileUpload.RejectedFile: [0.71, 0.45]
    A11yPagination: [0.63, 0.16]
    FileUpload.AcceptedFile: [0.52, 0.48]
    ComponentGuide: [0.50, 0.05]
```

The most similar is Pagination.FirstPageTrigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | — |
| [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | — |
| [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | — |
| [Pagination.Item](spark-ui-components-pagination-item.md) | @spark-ui/components | React | 84.2 | Both are list items. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has an icon in a list item, a link in a list item and an icon in a link. Only Pagination.Item has a link in a button. |
| [FileUpload.RejectedFile](spark-ui-components-fileupload-rejectedfile.md) | @spark-ui/components | React | 80.0 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, and has a link in a list item and an icon in a link. |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | This one is a list item and A11yPagination is a region. Only A11yPagination has a list item in a region, a link in a button and a navigation in a region. |
| [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md) | @spark-ui/components | React | 81.7 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, and has a link in a list item and an icon in a link. Only FileUpload.AcceptedFile has a progress bar that can describe its value in words, carry a label and keep a value within limits. |
| [ComponentGuide](spark-componentguide.md) | spark | React | 56.0 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has an icon in a list item, a link in a list item and an icon in a link. Only ComponentGuide has a navigation that can carry a label, has text that can be hidden, and has text in a navigation. Not found in ComponentGuide: what it is for. |
