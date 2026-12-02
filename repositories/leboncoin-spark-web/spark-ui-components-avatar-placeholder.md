---
component: leboncoin/spark-web#packages/components/src/avatar/AvatarPlaceholder.tsx:Avatar.Placeholder
name: Avatar.Placeholder
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.16
dimensions:
  accessibility: 1
  api-design: 0.6667
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 0
  performance: 0.7385
  resilience: 0.5
  security: 1
  testing: 0.74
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
  - peer-dependency-correctness
  - small-dependency-tree
  - translatable-text
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlides.tsx:Carousel.Slides
  - leboncoin/spark-web#packages/components/src/carousel/CarouselControls.tsx:Carousel.Controls
  - leboncoin/spark-web#packages/components/src/icon/Icon.tsx:Icon
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterContent.tsx:CircularMeter.Content
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlide.tsx:Carousel.Slide
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ed3988129f45
---

# Avatar.Placeholder

[← all components](../../README.md) · 78.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Avatar.Placeholder
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Avatar.Placeholder"]{1.000, 1.000, 0.667, 0.563, 0.740, 0.739, 1.000, 0.635, 0.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, children. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  text from computed  ·  aria-hidden="true"
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yAvatar](spark-a11yavatar.md) | 56.9 |

## How it compares

```mermaid
quadrantChart
    title Avatar.Placeholder
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Avatar.Placeholder: [0.93, 0.50] radius: 8, color: #1a7f37
    Carousel.Slides: [0.82, 0.55]
    Carousel.Controls: [0.53, 0.57]
    Icon: [0.40, 0.51]
    CircularMeter.Content: [0.35, 0.43]
    Carousel.Slide: [0.33, 0.56]
    Carousel.PagePicker: [0.23, 0.40]
    AlertDescription: [0.12, 0.10]
    SlotArea: [0.08, 0.24]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [Carousel.Slides](spark-ui-components-carousel-slides.md) |
| 0.14 | 1 | [Carousel.Controls](spark-ui-components-carousel-controls.md) |
| 0.15 | 1 | [Icon](spark-ui-components-icon.md) |
| 0.15 | 1 | [CircularMeter.Content](spark-ui-components-circularmeter-content.md) |
| 0.15 | 1 | [Carousel.Slide](spark-ui-components-carousel-slide.md) |
| 0.16 | 1 | [Carousel.PagePicker](spark-ui-components-carousel-pagepicker.md) |
| 0.17 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.17 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.17 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.18 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.18 | 2 | [Slider.MaxValue](spark-ui-components-slider-maxvalue.md), [Slider.MinValue](spark-ui-components-slider-minvalue.md) |
| 0.18 | 2 | [AnimatedButtons](spark-animatedbuttons.md), [Carousel.Viewport](spark-ui-components-carousel-viewport.md) |
| 0.18 | 1 | [ScrollingList.Controls](spark-ui-components-scrollinglist-controls.md) |
| 0.18 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.18 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.18 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.18 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.18 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.19 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.19 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.19 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.19 | 1 | [PurePanel](../ant-design-ant-design/antd-components-message-purepanel-purepanel.md) |
| 0.19 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.19 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.19 | 1 | [InputOTP.Separator](spark-ui-components-inputotp-separator.md) |
| 0.20 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-logo-logo.md) |
| 0.20 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.20 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.20 | 1 | [Overlay](../ant-design-ant-design/antd-components-popover-purepanel-overlay.md) |
| 0.20 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.20 | 2 | [FileUpload.Context](spark-ui-components-fileupload-context.md), [FormField.Control](spark-ui-components-formfield-control.md) |
| 0.20 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.20 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/avatar/AvatarPlaceholder.tsx`
- Read on 2026-12-02
- Fingerprint `ed3988129f45`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
