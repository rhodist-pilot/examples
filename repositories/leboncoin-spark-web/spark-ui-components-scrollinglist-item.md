---
component: leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListItem.tsx:ScrollingList.Item
name: ScrollingList.Item
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 85.87
dimensions:
  accessibility: 1
  api-design: 0.8333
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.6875
  i18n: 1
  performance: 0.697
  resilience: 0.75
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
  - huntabyte/bits-ui#docs/src/lib/components/markdown/li.svelte:Li
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlide.tsx:Carousel.Slide
  - tusen-ai/naive-ui#src/list/src/ListItem.tsx:ListItem
  - tusen-ai/naive-ui#src/typography/src/li.tsx:Li
  - ant-design/ant-design#components/breadcrumb/BreadcrumbSeparator.tsx:Breadcrumb.Separator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4d0e900cd9b2
---

# ScrollingList.Item

[← all components](../../README.md) · 85.9 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ScrollingList.Item
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ScrollingList.Item"]{1.000, 1.000, 0.833, 0.688, 0.700, 0.697, 1.000, 0.635, 1.000, 0.750, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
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
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Component    text from prop  ·  role="listitem"
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ScrollingList.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScrollingList.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    Li · docs: [0.82, 0.10]
    Carousel.Slide: [0.51, 0.45]
    ListItem: [0.34, 0.30]
    Li · naive-ui: [0.31, 0.32]
    Breadcrumb.Separator: [0.28, 0.33]
    NzTimelineItem: [0.14, 0.33]
    Menu.Submenu: [0.10, 0.49]
    Pagination.Ellipsis: [0.08, 0.39]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [Li · docs](../huntabyte-bits-ui/docs-li.md) |
| 0.26 | 1 | [Carousel.Slide](spark-ui-components-carousel-slide.md) |
| 0.27 | 1 | [ListItem](../tusen-ai-naive-ui/naive-ui-listitem.md) |
| 0.27 | 1 | [Li · naive-ui](../tusen-ai-naive-ui/naive-ui-li.md) |
| 0.27 | 1 | [Breadcrumb.Separator](../ant-design-ant-design/antd-breadcrumb-separator.md) |
| 0.28 | 1 | [NzTimelineItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztimelineitem.md) |
| 0.28 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.28 | 1 | [Pagination.Ellipsis](spark-ui-components-pagination-ellipsis.md) |
| 0.28 | 1 | [Avatar.Placeholder](spark-ui-components-avatar-placeholder.md) |
| 0.28 | 1 | [Carousel.Controls](spark-ui-components-carousel-controls.md) |
| 0.29 | 1 | [Carousel.Slides](spark-ui-components-carousel-slides.md) |
| 0.29 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.29 | 1 | [Avatar.User](spark-ui-components-avatar-user.md) |
| 0.29 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.29 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.29 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.29 | 1 | [CircularMeter.Content](spark-ui-components-circularmeter-content.md) |
| 0.29 | 1 | [Card.Content](spark-ui-components-card-content.md) |
| 0.29 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.29 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.30 | 1 | [Icon](spark-ui-components-icon.md) |
| 0.30 | 1 | [Button.Group](../ant-design-ant-design/antd-button-group.md) |
| 0.30 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.30 | 1 | [LinkBox.Raised](spark-ui-components-linkbox-raised.md) |
| 0.30 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.30 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.30 | 1 | [TextLink](spark-ui-components-textlink.md) |
| 0.30 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.30 | 1 | [Card.Type](spark-ui-components-card-type.md) |
| 0.30 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.30 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.30 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.30 | 1 | [FloatingLayer](../huntabyte-bits-ui/bits-ui-floatinglayer.md) |
| 0.30 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/scrolling-list/ScrollingListItem.tsx`
- Read on 2026-12-02
- Fingerprint `4d0e900cd9b2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
