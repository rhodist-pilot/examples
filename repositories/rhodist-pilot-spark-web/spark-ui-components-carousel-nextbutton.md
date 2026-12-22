---
name: Carousel.NextButton
repository: rhodist-pilot/spark-web
source: packages/components/src/carousel/CarouselNextButton.tsx
framework: React
written or installed: written
owner: none
score: 79.71
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Avatar.Action
  - Button
  - Carousel.PrevButton
  - Combobox.Disclosure
  - FileUpload.ItemDeleteTrigger
  - FileUpload.RejectedFileDeleteTrigger
  - ScrollingList.NextButton
  - ScrollingList.PrevButton
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Carousel.NextButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Carousel.NextButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Carousel.NextButton"]{1.0000, 1.0000, 0.8571, 0.7570, 0.7000, 0.1667, 0.9167, 0.8819, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 48383 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6336 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, ref. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ArrowVerticalRight"] --> c["Carousel.NextButton"]
  p1["Icon"] --> c
  p2["IconButton"] --> c
  c --> u0["OneSlidePerMove"]
  c --> u1["TwoSlidesPerPage"]
```

**Components built on Carousel.NextButton**

- [OneSlidePerMove](spark-oneslidepermove.md)
- [TwoSlidesPerPage](spark-twoslidesperpage.md)

## Similarity

```mermaid
quadrantChart
    title Carousel.NextButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Carousel.NextButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Carousel.PrevButton: [0.86, 0.50]
    Combobox.Disclosure: [0.86, 0.54]
    FileUpload.ItemDeleteTrigger: [0.86, 0.52]
    FileUpload.RejectedFileDeleteTrigger: [0.86, 0.52]
    ScrollingList.NextButton: [0.86, 0.47]
    ScrollingList.PrevButton: [0.86, 0.47]
    Avatar.Action: [0.85, 0.54]
    Button: [0.84, 0.60]
```

The most similar is Carousel.PrevButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) | @spark-ui/components | React | 79.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) | @spark-ui/components | React | 82.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md) | @spark-ui/components | React | 80.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) | @spark-ui/components | React | 80.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md) | @spark-ui/components | React | 78.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) | @spark-ui/components | React | 78.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Avatar.Action](spark-ui-components-avatar-action.md) | @spark-ui/components | React | 82.3 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Avatar.Action has room for content. |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon that can show content and draw a picture, and has text. |
