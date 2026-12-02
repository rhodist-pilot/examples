---
component: ant-design/ant-design#components/spin/index.tsx:Spin
name: Spin
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 79.35
dimensions:
  accessibility: 1
  api-design: 0.7092
  code-quality: 0.9289
  composition: 1
  dependencies: 1
  documentation: 0.2321
  i18n: 0.6667
  performance: 0.5
  resilience: 0.375
  security: 1
  testing: 0.84
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - simple-functions
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/empty/index.tsx:Empty
  - ant-design/ant-design#components/result/index.tsx:Result
  - ant-design/ant-design#components/card/CardMeta.tsx:Card.Meta
  - ant-design/ant-design#components/carousel/index.tsx:Carousel
  - ant-design/ant-design#components/watermark/index.tsx:Watermark
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d2936e719873
---

# Spin

[← all components](../../README.md) · 79.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Spin
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Spin"]{1.000, 1.000, 0.709, 0.232, 0.840, 0.500, 0.929, 1.000, 0.667, 0.375, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 23%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 84% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 93% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 38%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Input defaults | API Design | 23% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 31% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, tip, description, wrapperClassName, children, percent, classNames, styles. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: tip (slot), description (slot). |
| Missing optional inputs | Resilience & Error Handling | 38% | Every optional input can be left out without breaking the component. | Add defensive access for the 10 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Complexity | Code Quality | 55% | No function in the component is too complex to follow. | The most complex function scores 19 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div             text from computed  ·  aria-live="polite"  ·  aria-busy="(dynamic)"
└─ div          text from prop  ·  when hasChildren is true
   └─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [List](antd-list.md) | 70.4 |
| [InternalTable](antd-internaltable.md) | 78.9 |

## How it compares

```mermaid
quadrantChart
    title Spin
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Spin: [0.93, 0.50] radius: 8, color: #1a7f37
    Empty: [0.82, 0.16]
    Result: [0.62, 0.26]
    Card.Meta: [0.52, 0.41]
    Carousel: [0.46, 0.37]
    Watermark · antd: [0.35, 0.10]
    Badge.Ribbon: [0.30, 0.27]
    Item: [0.15, 0.32]
    PurePanel · antd: [0.08, 0.19]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.23 | 1 | [Result](antd-result.md) |
| 0.24 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.25 | 1 | [Carousel](antd-carousel.md) |
| 0.26 | 1 | [Watermark · antd](antd-watermark.md) |
| 0.26 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.27 | 1 | [Item](antd-item.md) |
| 0.28 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.28 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.28 | 1 | [Space](antd-space.md) |
| 0.29 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.29 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.29 | 1 | [Circle](antd-circle.md) |
| 0.29 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.30 | 1 | [Badge](antd-badge.md) |
| 0.30 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.30 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.31 | 1 | [Meta](antd-meta.md) |
| 0.31 | 1 | [InfiniteScroll](../ankeetmaini-react-infinite-scroll-component/react-infinite-scroll-component-infinitescroll.md) |
| 0.31 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.31 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.33 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.33 | 2 | [AlertDialog.Body](../leboncoin-spark-web/spark-ui-components-alertdialog-body.md), [Dialog.Body](../leboncoin-spark-web/spark-ui-components-dialog-body.md) |
| 0.33 | 1 | [TopAppBarLayout](../leboncoin-spark-android/spark-topappbarlayout.md) |
| 0.33 | 1 | [Divider](antd-divider.md) |
| 0.33 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.33 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.33 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.33 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.34 | 2 | [ListItem](../leboncoin-spark-android/spark-listitem.md), [SparkListItem](../leboncoin-spark-android/spark-sparklistitem.md) |
| 0.34 | 1 | [Progress](antd-components-progress-progress-progress.md) |
| 0.34 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.35 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.35 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.35 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.35 | 1 | [Watermark · naive-ui](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.35 | 1 | [SparkBadgedBox](../leboncoin-spark-android/spark-sparkbadgedbox.md) |
| 0.35 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/spin/index.tsx`
- Read on 2026-12-02
- Fingerprint `d2936e719873`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
