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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 68.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 9.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `FileUploadAcceptedFile.tsx:46`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
