---
name: FileUpload.RejectedFileDeleteTrigger
repository: rhodist-pilot/spark-web
source: packages/components/src/file-upload/FileUploadRejectedFileDeleteTrigger.tsx
framework: React
written or installed: written
owner: none
score: 80.82
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Avatar.Action
  - Button
  - Carousel.NextButton
  - Carousel.PrevButton
  - Combobox.Disclosure
  - FileUpload.ItemDeleteTrigger
  - ScrollingList.NextButton
  - ScrollingList.PrevButton
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# FileUpload.RejectedFileDeleteTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FileUpload.RejectedFileDeleteTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FileUpload.RejectedFileDeleteTrigger"]{1.0000, 1.0000, 0.6667, 0.6458, 0.8308, 0.1667, 0.9042, 0.8819, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 59.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Close"] --> c["FileUpload.RejectedFileDeleteTrigger"]
  p1["Icon"] --> c
  p2["IconButton"] --> c
  c --> u0["FileUpload.RejectedFile"]
```

**Components built on FileUpload.RejectedFileDeleteTrigger**

- [FileUpload.RejectedFile](spark-ui-components-fileupload-rejectedfile.md)

## Similarity

```mermaid
quadrantChart
    title FileUpload.RejectedFileDeleteTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FileUpload.RejectedFileDeleteTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Carousel.NextButton: [0.86, 0.48]
    Carousel.PrevButton: [0.86, 0.48]
    Combobox.Disclosure: [0.86, 0.52]
    FileUpload.ItemDeleteTrigger: [0.86, 0.50]
    ScrollingList.NextButton: [0.86, 0.46]
    ScrollingList.PrevButton: [0.86, 0.46]
    Avatar.Action: [0.85, 0.52]
    Button: [0.84, 0.58]
```

The most similar is Carousel.NextButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | @spark-ui/components | React | 79.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) | @spark-ui/components | React | 79.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) | @spark-ui/components | React | 82.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md) | @spark-ui/components | React | 80.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md) | @spark-ui/components | React | 78.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) | @spark-ui/components | React | 78.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Avatar.Action](spark-ui-components-avatar-action.md) | @spark-ui/components | React | 82.3 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Avatar.Action has room for content. |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon that can show content and draw a picture, and has text. |
