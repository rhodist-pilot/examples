---
component: ant-design/ant-design#components/popover/PurePanel.tsx:Overlay
name: Overlay
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 72.29
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.4
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/card/CardMeta.tsx:Card.Meta
  - ant-design/ant-design#components/message/PurePanel.tsx:PurePanel
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlides.tsx:Carousel.Slides
  - ant-design/ant-design#components/empty/index.tsx:Empty
  - ant-design/ant-design#components/space/Item.tsx:Item
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 60a4c2d4f9cb
---

# Overlay

[← all components](../../README.md) · 72.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Overlay
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Overlay"]{1.000, 0.500, 0.143, 0.580, 0.500, 1.000, 1.000, 1.000, 0.400, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 40%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, title, content, classNames, styles. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: title (slot), content (slot). |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 40% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ div    text from prop  ·  when isReactRenderable(…) is true
└─ div    text from prop  ·  when isReactRenderable(…) is true
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Overlay
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Overlay: [0.93, 0.50] radius: 8, color: #1a7f37
    Card.Meta: [0.82, 0.65]
    PurePanel · antd: [0.73, 0.32]
    Carousel.Slides: [0.59, 0.78]
    Empty: [0.29, 0.46]
    Item: [0.23, 0.59]
    Avatar.Placeholder: [0.17, 0.68]
    PurePanel · antd: [0.16, 0.49]
    Table.Grid: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.16 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.17 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.19 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.19 | 1 | [Item](antd-item.md) |
| 0.20 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.20 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.20 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.21 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.21 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.21 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.22 | 1 | [Skeleton.Node](antd-skeleton-node.md) |
| 0.22 | 1 | [Result](antd-result.md) |
| 0.22 | 1 | [SparkBadgedBox](../leboncoin-spark-android/spark-sparkbadgedbox.md) |
| 0.22 | 1 | [Circle](antd-circle.md) |
| 0.22 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.22 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.23 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.23 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.23 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.23 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.23 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.23 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.24 | 1 | [BackdropStack](../leboncoin-spark-android/spark-catalog-backdropstack.md) |
| 0.24 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.24 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.24 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.24 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.24 | 1 | [InternalPanel](antd-internalpanel.md) |
| 0.25 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.25 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.25 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.25 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.25 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.25 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.25 | 1 | [Combobox.Empty](../leboncoin-spark-web/spark-ui-components-combobox-empty.md) |
| 0.26 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/popover/PurePanel.tsx`
- Read on 2026-12-02
- Fingerprint `60a4c2d4f9cb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
