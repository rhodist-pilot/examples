---
name: Carousel.Slide
repository: rhodist-pilot/spark-web
source: packages/components/src/carousel/CarouselSlide.tsx
framework: React
written or installed: written
owner: none
score: 80.96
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
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Carousel.Slide

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Carousel.Slide
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Carousel.Slide"]{1.0000, 1.0000, 0.7500, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 19.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: isSnapPoint, children, index, totalSlides, className. Say what each one controls, which values it accepts and its default. _Effort: small._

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
  c["Carousel.Slide"] --> u0["OneSlidePerMove"]
  c --> u1["TwoSlidesPerPage"]
```

**Components built on Carousel.Slide**

- [OneSlidePerMove](spark-oneslidepermove.md)
- [TwoSlidesPerPage](spark-twoslidesperpage.md)

## Similarity

```mermaid
quadrantChart
    title Carousel.Slide
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Carousel.Slide: [0.93, 0.50] radius: 8, color: #1a7f37
    DrawerViewport: [0.48, 0.52]
    Logo: [0.48, 0.36]
    NzAlertMarquee: [0.48, 0.54]
    WaTooltip: [0.48, 0.34]
    AlertDialog.Overlay: [0.46, 0.39]
    Avatar.Placeholder: [0.46, 0.50]
    CollapsibleContent: [0.46, 0.45]
    ComboboxArrow: [0.46, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) | @base-ui/react | React | 82.4 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [Logo](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-examples-command-logo-logo.md) | docs | Svelte | 72.5 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [NzAlertMarquee](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) | ng-zorro-antd | Angular | 83.2 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [WaTooltip](../rhodist-pilot-webawesome/awesome-me-webawesome-watooltip.md) | @awesome.me/webawesome | Lit | 71.6 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in AlertDialog.Overlay: what it is for and what it is made of. |
| [Avatar.Placeholder](spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in Avatar.Placeholder: what it is for and what it is made of. |
| [CollapsibleContent](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsiblecontent.md) | @radix-ui/react-collapsible | React | 78.0 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in CollapsibleContent: what it is for and what it is made of. |
| [ComboboxArrow](../mui-base-ui/base-ui-react-comboboxarrow.md) | @base-ui/react | React | 84.6 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in ComboboxArrow: what it is for and what it is made of. |
