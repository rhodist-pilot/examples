---
name: Carousel.PageIndicator
repository: rhodist-pilot/spark-web
source: packages/components/src/carousel/CarouselPageIndicator.tsx
framework: React
written or installed: written
owner: none
score: 83.14
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - AddButton
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Carousel.PageIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Carousel.PageIndicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Carousel.PageIndicator"]{1.0000, 1.0000, 0.7778, 0.5625, 0.7692, 0.1667, 1.0000, 0.8819, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, aria-label, index, className, unstyled, intent. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Carousel.PageIndicator"] --> u0["OneSlidePerMove"]
  c --> u1["TwoSlidesPerPage"]
```

**Components built on Carousel.PageIndicator**

- [OneSlidePerMove](spark-oneslidepermove.md)
- [TwoSlidesPerPage](spark-twoslidesperpage.md)

## Similarity

```mermaid
quadrantChart
    title Carousel.PageIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Carousel.PageIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    AddButton: [0.76, 0.32]
    IconButton: [0.64, 0.15]
    CopyCodeButton: [0.63, 0.23]
    NzModalClose: [0.63, 0.48]
    PaginationPage: [0.63, 0.25]
    BaseAction: [0.61, 0.40]
    Button · docs: [0.61, 0.28]
    Button · playground-vue: [0.61, 0.19]
```

The most similar is AddButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 72.6 | Both are buttons. Both have a button that can carry a label, show content and be pressed. | Only this one has room for content in a button. Only AddButton can appear only sometimes. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both have a button that can carry a label, show content and be pressed. | Only this one has room for content in a button. Only IconButton has a button that can be disabled. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has a button that can show content, and has room for content in a button. Only CopyCodeButton can appear only sometimes. |
| [NzModalClose](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) | ng-zorro-antd | Angular | 81.6 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has a button that can show content, and has room for content in a button. Only NzModalClose has text in a button. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both are buttons. Both have a button that can carry a label, show content and be pressed, and have room for content in a button. | Only PaginationPage can appear only sometimes, has a button that can respond to keys, and has room for content. |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can carry a label. |
| [Button · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can carry a label. |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can carry a label. |
