---
component: leboncoin/spark-web#packages/components/src/carousel/CarouselSlide.tsx:Carousel.Slide
name: Carousel.Slide
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 81.96
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.7053
  resilience: 0.4
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/avatar/AvatarPlaceholder.tsx:Avatar.Placeholder
  - leboncoin/spark-web#packages/components/src/carousel/CarouselControls.tsx:Carousel.Controls
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlides.tsx:Carousel.Slides
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterContent.tsx:CircularMeter.Content
  - ant-design/ant-design#components/space/Addon.tsx:Space.Addon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d7a1b8782715
---

# Carousel.Slide

[← all components](../../README.md) · 82.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Carousel.Slide
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Carousel.Slide"]{1.000, 1.000, 0.750, 0.563, 0.700, 0.705, 1.000, 0.635, 1.000, 0.400, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 71% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 40%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isSnapPoint, children, index, totalSlides, className. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing optional inputs | Resilience & Error Handling | 40% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div          text from prop  ·  aria-hidden="(dynamic)"
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [OneSlidePerMove](spark-oneslidepermove.md) | 65.7 |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | 65.7 |

## How it compares

```mermaid
quadrantChart
    title Carousel.Slide
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Carousel.Slide: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar.Placeholder: [0.82, 0.38]
    Carousel.Controls: [0.45, 0.53]
    Carousel.Slides: [0.37, 0.48]
    CircularMeter.Content: [0.30, 0.24]
    Space.Addon: [0.29, 0.29]
    Skeleton.Node: [0.12, 0.36]
    NIconWrapper: [0.10, 0.18]
    Timeline: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Avatar.Placeholder](spark-ui-components-avatar-placeholder.md) |
| 0.18 | 1 | [Carousel.Controls](spark-ui-components-carousel-controls.md) |
| 0.19 | 1 | [Carousel.Slides](spark-ui-components-carousel-slides.md) |
| 0.19 | 1 | [CircularMeter.Content](spark-ui-components-circularmeter-content.md) |
| 0.19 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.20 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.21 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.21 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.21 | 1 | [Icon](spark-ui-components-icon.md) |
| 0.21 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.21 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-logo-logo.md) |
| 0.21 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.21 | 1 | [ScrollingList.Controls](spark-ui-components-scrollinglist-controls.md) |
| 0.21 | 2 | [AnimatedButtons](spark-animatedbuttons.md), [Carousel.Viewport](spark-ui-components-carousel-viewport.md) |
| 0.21 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.22 | 1 | [Carousel.PagePicker](spark-ui-components-carousel-pagepicker.md) |
| 0.22 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.22 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.22 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.23 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.23 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.23 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.23 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.23 | 2 | [Slider.MaxValue](spark-ui-components-slider-maxvalue.md), [Slider.MinValue](spark-ui-components-slider-minvalue.md) |
| 0.23 | 1 | [GridItem](../tusen-ai-naive-ui/naive-ui-griditem.md) |
| 0.23 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.23 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.23 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.23 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.24 | 1 | [InputOTP.Group](spark-ui-components-inputotp-group.md) |
| 0.24 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.24 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.24 | 2 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md), [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.24 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.24 | 1 | [PurePanel](../ant-design-ant-design/antd-components-message-purepanel-purepanel.md) |
| 0.24 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/carousel/CarouselSlide.tsx`
- Read on 2026-12-02
- Fingerprint `d7a1b8782715`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
