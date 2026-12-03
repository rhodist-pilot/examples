---
component: huntabyte/bits-ui#docs/src/lib/components/demo-container.svelte:DemoContainer
name: DemoContainer
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 65.42
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - import-hygiene
  - input-defaults
  - input-documentation
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListControls.tsx:ScrollingList.Controls
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlides.tsx:Carousel.Slides
  - huntabyte/bits-ui#docs/src/lib/components/demo-code-container.svelte:DemoCodeContainer
  - ant-design/ant-design#components/skeleton/Node.tsx:Skeleton.Node
  - leboncoin/spark-web#packages/components/src/carousel/CarouselPagePicker.tsx:Carousel.PagePicker
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: a0d9a50d31dc
---

# DemoContainer

[← all components](../../README.md) · 65.4 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DemoContainer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DemoContainer"]{1.000, 0.750, 0.000, 0.000, 1.000, 0.917, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: align, size, class, name, componentName, wrapperClass, children. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 48% | The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What it renders

4 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
│  └─ slot           slot: default
└─ OpenInStackblitz  when name is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [OpenInStackblitz](docs-openinstackblitz.md) | `./open-in-stackblitz.svelte` | 63.6 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) | 54.9 |
| [MeterDemoCustom](docs-meterdemocustom.md) | 56.3 |
| [ProgressDemoCustom](docs-progressdemocustom.md) | 56.3 |
| [CheckboxDemoCustom](docs-checkboxdemocustom.md) | 57.4 |
| [AccordionDemoCustom](docs-accordiondemocustom.md) | 57.6 |
| [SwitchDemoCustom](docs-switchdemocustom.md) | 58.2 |
| [ScrollAreaDemoCustom](docs-scrollareademocustom.md) | 58.3 |
| [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) | 58.4 |
| [ComponentPreview](docs-componentpreview.md) | 59.5 |

## How it compares

```mermaid
quadrantChart
    title DemoContainer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DemoContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollingList.Controls: [0.82, 0.86]
    Carousel.Slides: [0.39, 0.78]
    DemoCodeContainer: [0.20, 0.43]
    Skeleton.Node: [0.20, 0.74]
    Carousel.PagePicker: [0.14, 0.59]
    WaCallout: [0.13, 0.64]
    Stack: [0.09, 0.90]
    Icon: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.24 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.25 | 1 | [DemoCodeContainer](docs-democodecontainer.md) |
| 0.25 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.26 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.26 | 1 | [WaCallout](../shoelace-style-webawesome/awesome-me-webawesome-wacallout.md) |
| 0.26 | 1 | [Stack](../acme-ui-components/fixture-scoring-layout-primitive-stack.md) |
| 0.26 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.26 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.26 | 1 | [BackLayerTransition](../leboncoin-spark-android/spark-catalog-backlayertransition.md) |
| 0.27 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.27 | 1 | [Circle](../ant-design-ant-design/antd-circle.md) |
| 0.27 | 1 | [CommandWrapper](docs-commandwrapper.md) |
| 0.27 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.27 | 1 | [PurePanel](../ant-design-ant-design/antd-components-notification-purepanel-purepanel.md) |
| 0.27 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.28 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.28 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.28 | 1 | [Overlay](../ant-design-ant-design/antd-components-popover-purepanel-overlay.md) |
| 0.28 | 1 | [WaButtonGroup](../shoelace-style-webawesome/awesome-me-webawesome-wabuttongroup.md) |
| 0.28 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.28 | 1 | [Avatar.Group](../ant-design-ant-design/antd-avatar-group.md) |
| 0.28 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.28 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.28 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.28 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.28 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.28 | 1 | [ComponentPreview](docs-componentpreview.md) |
| 0.28 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.28 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.28 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.28 | 1 | [Logo](docs-docs-src-lib-components-examples-command-logo-logo.md) |
| 0.29 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.29 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.29 | 1 | [AlertDescription](docs-alertdescription.md) |
| 0.29 | 1 | [OpenInStackblitz](docs-openinstackblitz.md) |
| 0.29 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.29 | 1 | [WaToast](../shoelace-style-webawesome/awesome-me-webawesome-watoast.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demo-container.svelte`
- Read on 2026-12-02
- Fingerprint `a0d9a50d31dc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
