---
component: leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListControls.tsx:ScrollingList.Controls
name: ScrollingList.Controls
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 85.92
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.6875
  i18n: 1
  performance: 0.7385
  resilience: 1
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/carousel/CarouselControls.tsx:Carousel.Controls
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterContent.tsx:CircularMeter.Content
  - leboncoin/spark-web#documentation/components/AnimatedHero.tsx:AnimatedButtons
  - leboncoin/spark-web#packages/components/src/carousel/CarouselViewport.tsx:Carousel.Viewport
  - leboncoin/spark-web#packages/components/src/icon/Icon.tsx:Icon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: cd291c1ddab7
---

# ScrollingList.Controls

[← all components](../../README.md) · 85.9 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ScrollingList.Controls
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ScrollingList.Controls"]{1.000, 0.833, 0.688, 0.700, 0.739, 1.000, 0.635, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div          text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ScrollingList.Controls
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScrollingList.Controls: [0.93, 0.50] radius: 8, color: #1a7f37
    Carousel.Controls: [0.82, 0.46]
    CircularMeter.Content: [0.29, 0.34]
    AnimatedButtons +1 tied: [0.26, 0.31]
    Icon: [0.14, 0.41]
    CommandWrapper: [0.13, 0.27]
    Steps: [0.12, 0.10]
    Skeleton.Node: [0.09, 0.39]
    Space.Addon: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [Carousel.Controls](spark-ui-components-carousel-controls.md) |
| 0.16 | 1 | [CircularMeter.Content](spark-ui-components-circularmeter-content.md) |
| 0.16 | 2 | [AnimatedButtons](spark-animatedbuttons.md), [Carousel.Viewport](spark-ui-components-carousel-viewport.md) |
| 0.17 | 1 | [Icon](spark-ui-components-icon.md) |
| 0.17 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.17 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.18 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.18 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.18 | 1 | [Avatar.Placeholder](spark-ui-components-avatar-placeholder.md) |
| 0.18 | 1 | [Carousel.Slides](spark-ui-components-carousel-slides.md) |
| 0.19 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.19 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.19 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.19 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.19 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.19 | 1 | [InputOTP.Group](spark-ui-components-inputotp-group.md) |
| 0.19 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.19 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.19 | 1 | [WaButtonGroup](../shoelace-style-webawesome/awesome-me-webawesome-wabuttongroup.md) |
| 0.20 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.20 | 1 | [BackLayerTransition](../leboncoin-spark-android/spark-catalog-backlayertransition.md) |
| 0.20 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.20 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.20 | 1 | [InputOTP.Separator](spark-ui-components-inputotp-separator.md) |
| 0.21 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.21 | 1 | [Carousel.PagePicker](spark-ui-components-carousel-pagepicker.md) |
| 0.21 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.21 | 1 | [Carousel.Slide](spark-ui-components-carousel-slide.md) |
| 0.21 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.21 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.21 | 2 | [FileUpload.Context](spark-ui-components-fileupload-context.md), [FormField.Control](spark-ui-components-formfield-control.md) |
| 0.21 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.22 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.22 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/scrolling-list/ScrollingListControls.tsx`
- Read on 2026-12-02
- Fingerprint `cd291c1ddab7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
