---
component: ankeetmaini/react-infinite-scroll-component#src/index.tsx:InfiniteScroll
name: InfiniteScroll
repository: ankeetmaini/react-infinite-scroll-component
origin: installed
owner: ankeet.maini@gmail.com
ownerSource: manifest
version: 7.2.1
score: 55.73
dimensions:
  accessibility: 0
  api-design: 0.4796
  code-quality: 0.7444
  composition: 1
  dependencies: 1
  documentation: 0.675
  i18n: 0.3333
  performance: 1
  resilience: 0.4444
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - boolean-input-hygiene
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-inputs
  - input-defaults
  - input-naming
  - null-tolerance
  - semantic-elements
  - simple-functions
  - test-existence
  - translatable-text
  - usage-guidance
similar:
  - ant-design/ant-design#components/spin/index.tsx:Spin
  - ant-design/ant-design#components/carousel/index.tsx:Carousel
  - ant-design/ant-design#components/watermark/index.tsx:Watermark
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:TopAppBarLayout
  - ant-design/ant-design#components/drawer/DrawerPanel.tsx:DrawerPanel
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 76f3e8b09be4
---

# InfiniteScroll

[← all components](../../README.md) · 55.7 · react · ankeetmaini/react-infinite-scroll-component

**Author:** <ankeet.maini@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title InfiniteScroll
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["InfiniteScroll"]{0.000, 1.000, 0.480, 0.675, 0.000, 1.000, 0.744, 1.000, 0.333, 0.444, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 0 of 1 | 0%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 6 | 48%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 68%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 74% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 33%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 44%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 23 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 57 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: loader (slot), endMessage (slot), pullDownToRefreshContent (slot), releaseToRefreshContent (slot). |
| Translatable text | Internationalization | 33% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Input defaults | API Design | 36% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 44% | Every optional input can be left out without breaking the component. | Add defensive access for the 10 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Boolean inputs | API Design | 67% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: hasMore / hasChildren. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/index.tsx:208` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'dataLength', 'initialScrollY', 'height', 'refreshFunction', 'getScrollableNode', and 'pullDownToRefresh' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

5 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div          text from computed  ·  role="(dynamic)"
   ├─ div       when pullDownToRefresh is true  ·  1 styles, 1 hardcoded
   │  └─ div    text from computed  ·  1 styles, 1 hardcoded
   └─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 1 hardcoded style value that could come from design tokens.
- (~) **div** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title InfiniteScroll
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    InfiniteScroll: [0.93, 0.50] radius: 8, color: #1a7f37
    Spin: [0.82, 0.90]
    Carousel: [0.44, 0.86]
    Watermark · antd: [0.33, 0.74]
    TopAppBarLayout: [0.18, 0.85]
    DrawerPanel: [0.15, 0.70]
    Circle: [0.13, 0.82]
    Carousel.Slide: [0.09, 0.90]
    Empty: [0.08, 0.76]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [Spin](../ant-design-ant-design/antd-spin.md) |
| 0.35 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.37 | 1 | [Watermark · antd](../ant-design-ant-design/antd-watermark.md) |
| 0.38 | 1 | [TopAppBarLayout](../leboncoin-spark-android/spark-topappbarlayout.md) |
| 0.39 | 1 | [DrawerPanel](../ant-design-ant-design/antd-drawerpanel.md) |
| 0.39 | 1 | [Circle](../ant-design-ant-design/antd-circle.md) |
| 0.39 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.39 | 1 | [Empty](../ant-design-ant-design/antd-components-empty-index-empty.md) |
| 0.40 | 1 | [Result](../ant-design-ant-design/antd-result.md) |
| 0.40 | 1 | [List](../ant-design-ant-design/antd-list.md) |
| 0.40 | 1 | [BorderBeam](../ant-design-ant-design/antd-borderbeam.md) |
| 0.41 | 1 | [Layout.Sider](../ant-design-ant-design/antd-layout-sider.md) |
| 0.41 | 1 | [Item](../ant-design-ant-design/antd-item.md) |
| 0.41 | 1 | [CollapsePanel](../ant-design-ant-design/antd-collapsepanel.md) |
| 0.41 | 1 | [Line](../ant-design-ant-design/antd-line.md) |
| 0.41 | 1 | [SparkSegmentedGauge](../leboncoin-spark-android/spark-sparksegmentedgauge.md) |
| 0.41 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.41 | 1 | [Steps](../ant-design-ant-design/antd-components-progress-steps-steps.md) |
| 0.42 | 1 | [Badge](../ant-design-ant-design/antd-badge.md) |
| 0.42 | 1 | [Badge.Ribbon](../ant-design-ant-design/antd-badge-ribbon.md) |
| 0.42 | 1 | [Space](../ant-design-ant-design/antd-space.md) |
| 0.42 | 1 | [Meta](../ant-design-ant-design/antd-meta.md) |
| 0.42 | 1 | [Affix](../ant-design-ant-design/antd-affix.md) |
| 0.42 | 1 | [SparkBadgedBox](../leboncoin-spark-android/spark-sparkbadgedbox.md) |
| 0.42 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.42 | 1 | [Watermark · naive-ui](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.43 | 1 | [Card.Meta](../ant-design-ant-design/antd-card-meta.md) |
| 0.43 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.43 | 1 | [Transfer.List](../ant-design-ant-design/antd-transfer-list.md) |
| 0.43 | 1 | [SparkDropdownMenuItem](../leboncoin-spark-android/spark-sparkdropdownmenuitem.md) |
| 0.43 | 1 | [SparkToggleLabelledContainer](../leboncoin-spark-android/spark-sparktogglelabelledcontainer.md) |
| 0.43 | 1 | [SparkNavigationBar](../leboncoin-spark-android/spark-sparknavigationbar.md) |
| 0.43 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.43 | 2 | [ListItem](../leboncoin-spark-android/spark-listitem.md), [SparkListItem](../leboncoin-spark-android/spark-sparklistitem.md) |
| 0.43 | 1 | [BackTop](../ant-design-ant-design/antd-components-float-button-backtop-backtop.md) |
| 0.43 | 1 | [PurePanel](../ant-design-ant-design/antd-components-notification-purepanel-purepanel.md) |
| 0.43 | 1 | [SparkAvatar](../leboncoin-spark-android/spark-sparkavatar.md) |
| 0.43 | 1 | [BackdropScaffold](../leboncoin-spark-android/spark-catalog-backdropscaffold.md) |
| 0.43 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/index.tsx`
- Read on 2026-12-02
- Fingerprint `76f3e8b09be4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
