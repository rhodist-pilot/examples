---
name: FileUpload.AcceptedFile
repository: rhodist-pilot/spark-web
source: packages/components/src/file-upload/FileUploadAcceptedFile.tsx
framework: React
written or installed: written
owner: none
score: 81.69
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FileUpload.AcceptedFile

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FileUpload.AcceptedFile
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FileUpload.AcceptedFile"]{1.0000, 1.0000, 0.8333, 0.7292, 0.7800, 0.1667, 1.0000, 0.8819, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 68552 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9301 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `FileUploadAcceptedFile.tsx:46`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["FileUpload.AcceptedFile"]
  p1["ItemDeleteTrigger"] --> c
  p2["Progress"] --> c
  c --> u0["A11yFileUpload"]
```

**Components built on FileUpload.AcceptedFile**

- [A11yFileUpload](spark-a11yfileupload.md)

## Similarity

```mermaid
quadrantChart
    title FileUpload.AcceptedFile
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FileUpload.AcceptedFile: [0.93, 0.50] radius: 8, color: #1a7f37
    FileUpload.RejectedFile: [0.57, 0.47]
    Pagination.FirstPageTrigger: [0.52, 0.52]
    Pagination.LastPageTrigger: [0.52, 0.52]
    Pagination.NextTrigger: [0.52, 0.52]
    Pagination.PrevTrigger: [0.52, 0.52]
    Pagination.Item: [0.49, 0.54]
    A11yPopover: [0.38, 0.13]
    Carousel.NextButton: [0.35, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FileUpload.RejectedFile](spark-ui-components-fileupload-rejectedfile.md) | @spark-ui/components | React | 80.0 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a progress bar that can describe its value in words, carry a label and keep a value within limits. |
| [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a progress bar that can describe its value in words, carry a label and keep a value within limits. Only Pagination.FirstPageTrigger has a link that can go somewhere, and has a link in a list item and an icon in a link. |
| [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a progress bar that can describe its value in words, carry a label and keep a value within limits. Only Pagination.LastPageTrigger has a link that can go somewhere, and has a link in a list item and an icon in a link. |
| [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a progress bar that can describe its value in words, carry a label and keep a value within limits. Only Pagination.NextTrigger has a link that can go somewhere, and has a link in a list item and an icon in a link. |
| [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a progress bar that can describe its value in words, carry a label and keep a value within limits. Only Pagination.PrevTrigger has a link that can go somewhere, and has a link in a list item and an icon in a link. |
| [Pagination.Item](spark-ui-components-pagination-item.md) | @spark-ui/components | React | 84.2 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a progress bar that can describe its value in words, carry a label and keep a value within limits. Only Pagination.Item has a link that can go somewhere, and has a link in a button and room for content in a link. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | This one is a list item and A11yPopover is a region. Only this one has a progress bar that can describe its value in words, keep a value within limits and hold a value. Only A11yPopover has a button in a region and room for content in a region. |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | @spark-ui/components | React | 79.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | This one is a list item and Carousel.NextButton is a button. Only this one has a progress bar that can describe its value in words, carry a label and keep a value within limits. Only Carousel.NextButton has text and an icon. |
