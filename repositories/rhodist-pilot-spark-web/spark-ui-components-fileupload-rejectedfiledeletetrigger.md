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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 59270 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, onClick. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
