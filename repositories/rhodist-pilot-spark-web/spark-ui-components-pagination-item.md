---
name: Pagination.Item
repository: rhodist-pilot/spark-web
source: packages/components/src/pagination/PaginationItem.tsx
framework: React
written or installed: written
owner: none
score: 84.23
findings:
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - validated urls
  - visual regression baseline
very similar components:
  - Pagination.FirstPageTrigger
  - Pagination.LastPageTrigger
  - Pagination.NextTrigger
  - Pagination.PrevTrigger
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Pagination.Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Pagination.Item
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Pagination.Item"]{1.0000, 1.0000, 0.7143, 0.7500, 0.8000, 0.1667, 1.0000, 0.8819, 1.0000, 0.5000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, value, ref, children, className, href. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Pagination.Item"]
  c --> u0["A11yPagination"]
```

**Components built on Pagination.Item**

- [A11yPagination](spark-a11ypagination.md)

## Similarity

```mermaid
quadrantChart
    title Pagination.Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Pagination.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    Pagination.FirstPageTrigger: [0.78, 0.48]
    Pagination.LastPageTrigger: [0.78, 0.48]
    Pagination.NextTrigger: [0.78, 0.48]
    Pagination.PrevTrigger: [0.78, 0.48]
    FileUpload.RejectedFile: [0.70, 0.43]
    A11yPagination: [0.60, 0.14]
    ComponentGuide: [0.54, 0.03]
    IconButton: [0.53, 0.48]
```

The most similar is Pagination.FirstPageTrigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a link in a button. Only Pagination.FirstPageTrigger has an icon in a list item, a link in a list item and an icon in a link. |
| [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a link in a button. Only Pagination.LastPageTrigger has an icon in a list item, a link in a list item and an icon in a link. |
| [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a link in a button. Only Pagination.NextTrigger has an icon in a list item, a link in a list item and an icon in a link. |
| [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a link in a button. Only Pagination.PrevTrigger has an icon in a list item, a link in a list item and an icon in a link. |
| [FileUpload.RejectedFile](spark-ui-components-fileupload-rejectedfile.md) | @spark-ui/components | React | 80.0 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a link that can go somewhere, and has a link in a button and room for content in a link. Only FileUpload.RejectedFile has an icon that can draw a picture, and has an icon in a list item and text in a list item. |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | This one is a list item and A11yPagination is a region. Only A11yPagination has a list item in a region, an icon in a list item and a link in a list item. |
| [ComponentGuide](spark-componentguide.md) | spark | React | 56.0 | Both have a button that can announce changes and show that it is busy, and have a link that can show content and go somewhere. | Only this one has a link in a button, a button in a list item and a list item. Only ComponentGuide has a navigation that can carry a label, has text that can be hidden, and has text in a navigation. Not found in ComponentGuide: what it is for. |
| [IconButton](spark-ui-components-iconbutton.md) | @spark-ui/components | React | 82.8 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | This one is a list item and IconButton is a button. Only this one has a link that can go somewhere, and has a link in a button and a button in a list item. |
