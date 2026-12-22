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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 31030 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, ref, children, className, href. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
