---
component: ant-design/ant-design#components/typography/Editable.tsx:Editable
name: Editable
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 73.2
dimensions:
  accessibility: 1
  api-design: 0.4847
  code-quality: 0.8942
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.3333
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/calendar/Header.tsx:CalendarHeader
  - ant-design/ant-design#components/watermark/index.tsx:Watermark
  - ant-design/ant-design#components/color-picker/components/ColorTrigger.tsx:ColorTrigger
  - ant-design/ant-design#components/back-top/index.tsx:BackTop
  - ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:InternalBreadcrumbItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fb488266f649
---

# Editable

[← all components](../../README.md) · 73.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Editable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Editable"]{1.000, 1.000, 0.485, 0.143, 0.800, 0.500, 0.894, 1.000, 0.000, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 6 | 48%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 89% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, value, aria-label, onSave, onCancel, onEnd, className, style, direction, maxLength, autoSize, enterIcon, component, classNames, styles. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 14% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/typography/Editable.tsx:59` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div          text from computed
└─ TextArea  onKeyDown onKeyUp onBlur  ·  aria-label="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| TextArea | `../input/TextArea` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Editable
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Editable: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarHeader: [0.82, 0.30]
    Watermark: [0.60, 0.41]
    ColorTrigger: [0.56, 0.27]
    BackTop · antd: [0.52, 0.22]
    InternalBreadcrumbItem: [0.23, 0.53]
    DrawerPanel: [0.15, 0.36]
    FilterSearch: [0.10, 0.17]
    ColorInput: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [CalendarHeader](antd-calendarheader.md) |
| 0.43 | 1 | [Watermark](antd-watermark.md) |
| 0.43 | 1 | [ColorTrigger](antd-colortrigger.md) |
| 0.43 | 1 | [BackTop · antd](antd-components-back-top-index-backtop.md) |
| 0.45 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.45 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.46 | 1 | [FilterSearch](antd-filtersearch.md) |
| 0.46 | 1 | [ColorInput](antd-colorinput.md) |
| 0.46 | 1 | [Statistic](antd-statistic.md) |
| 0.46 | 1 | [Item](antd-item.md) |
| 0.47 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.47 | 1 | [Circle](antd-circle.md) |
| 0.47 | 1 | [ColorSteppers](antd-colorsteppers.md) |
| 0.47 | 1 | [SegmentWrapper](../leboncoin-spark-android/spark-segmentwrapper.md) |
| 0.47 | 1 | [NavigationDrawerItem](../leboncoin-spark-android/spark-navigationdraweritem.md) |
| 0.47 | 1 | [BackTop · antd](antd-components-float-button-backtop-backtop.md) |
| 0.47 | 1 | [Affix](antd-affix.md) |
| 0.47 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.47 | 1 | [Tab](../leboncoin-spark-android/spark-tab.md) |
| 0.47 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.47 | 1 | [Overlay · antd](antd-components-popconfirm-purepanel-overlay.md) |
| 0.47 | 2 | [ColorHsbInput](antd-colorhsbinput.md), [ColorRgbInput](antd-colorrgbinput.md) |
| 0.47 | 1 | [Result](antd-result.md) |
| 0.47 | 1 | [Carousel](antd-carousel.md) |
| 0.47 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.47 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.47 | 1 | [Progress](antd-components-image-progress-progress.md) |
| 0.47 | 1 | [MasonryItem](antd-masonryitem.md) |
| 0.47 | 1 | [Input.Search](antd-input-search.md) |
| 0.47 | 1 | [Overlay · antd](antd-components-popover-purepanel-overlay.md) |
| 0.48 | 1 | [SparkChip](../leboncoin-spark-android/spark-sparkchip.md) |
| 0.48 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.48 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.48 | 1 | [Autofill](../leboncoin-spark-android/spark-core-autofill.md) |
| 0.48 | 1 | [IconButton](../leboncoin-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.48 | 1 | [Cell](antd-cell.md) |
| 0.48 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.48 | 1 | [CopyBtn](antd-copybtn.md) |
| 0.48 | 1 | [SparkTab](../leboncoin-spark-android/spark-sparktab.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/typography/Editable.tsx`
- Read on 2026-12-02
- Fingerprint `fb488266f649`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
