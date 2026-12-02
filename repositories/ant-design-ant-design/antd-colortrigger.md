---
component: ant-design/ant-design#components/color-picker/components/ColorTrigger.tsx:ColorTrigger
name: ColorTrigger
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 64.09
dimensions:
  accessibility: null
  api-design: 0.7
  code-quality: 0.9763
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.7856
  resilience: 0.1111
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:ChipSelectable
  - ant-design/ant-design#components/watermark/index.tsx:Watermark
  - ant-design/ant-design#components/statistic/Statistic.tsx:Statistic
  - ant-design/ant-design#components/masonry/MasonryItem.tsx:MasonryItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:Chip
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 837cedc56c83
---

# ColorTrigger

[← all components](../../README.md) · 64.1 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ColorTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ColorTrigger"]{1.000, 0.700, 0.143, 0.000, 0.786, 0.976, 1.000, 1.000, 0.111, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 70% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 79% |
| Code Quality | 0.08 | 70% | 8 of 8 | 98% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 11%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, disabled, format, color, open, showText, className, style, classNames, styles, onClick, onMouseEnter, onMouseLeave, activeIndex. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 11% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div     text from prop
└─ div  text from prop  ·  when showText is true
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ColorPicker](antd-colorpicker.md) | 72.5 |

## How it compares

```mermaid
quadrantChart
    title ColorTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ColorTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipSelectable: [0.82, 0.88]
    Watermark: [0.54, 0.58]
    Statistic: [0.45, 0.64]
    MasonryItem: [0.43, 0.64]
    Chip: [0.31, 0.90]
    BackTop · antd: [0.27, 0.47]
    BackTop · antd: [0.21, 0.63]
    Circular: [0.08, 0.79]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [ChipSelectable](../leboncoin-spark-android/spark-chipselectable.md) |
| 0.38 | 1 | [Watermark](antd-watermark.md) |
| 0.38 | 1 | [Statistic](antd-statistic.md) |
| 0.38 | 1 | [MasonryItem](antd-masonryitem.md) |
| 0.39 | 1 | [Chip](../leboncoin-spark-android/spark-chip.md) |
| 0.39 | 1 | [BackTop · antd](antd-components-back-top-index-backtop.md) |
| 0.39 | 1 | [BackTop · antd](antd-components-float-button-backtop-backtop.md) |
| 0.40 | 1 | [Circular](../leboncoin-spark-android/spark-circular.md) |
| 0.40 | 1 | [Card.Grid](antd-card-grid.md) |
| 0.40 | 1 | [Space.Compact](antd-space-compact.md) |
| 0.40 | 1 | [ColorPickerTrigger](../tusen-ai-naive-ui/naive-ui-colorpickertrigger.md) |
| 0.41 | 1 | [ListItem](antd-components-upload-uploadlist-listitem-listitem.md) |
| 0.41 | 1 | [Progress](antd-components-image-progress-progress.md) |
| 0.41 | 1 | [ExpandTrigger](../tusen-ai-naive-ui/naive-ui-expandtrigger.md) |
| 0.41 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.41 | 1 | [PanelHeader](../tusen-ai-naive-ui/naive-ui-panelheader.md) |
| 0.41 | 1 | [CalendarHeader](antd-calendarheader.md) |
| 0.41 | 1 | [Cell](../leboncoin-spark-android/spark-cell.md) |
| 0.41 | 1 | [ToggleBar](../tusen-ai-naive-ui/naive-ui-togglebar.md) |
| 0.42 | 1 | [Col](antd-col.md) |
| 0.42 | 1 | [ConfigedSegmentedControl](../leboncoin-spark-android/spark-catalog-configedsegmentedcontrol.md) |
| 0.42 | 1 | [TourPanel](antd-tourpanel.md) |
| 0.42 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.42 | 1 | [Badge](../tusen-ai-naive-ui/naive-ui-badge.md) |
| 0.42 | 1 | [OutlinedBorderContainerBox](../leboncoin-spark-android/spark-outlinedbordercontainerbox.md) |
| 0.42 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.42 | 1 | [Transfer.Operation](antd-transfer-operation.md) |
| 0.42 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.43 | 1 | [ConfiguredHighlightedCard](../leboncoin-spark-android/spark-catalog-configuredhighlightedcard.md) |
| 0.43 | 1 | [ToggleButton](../tusen-ai-naive-ui/naive-ui-togglebutton.md) |
| 0.43 | 1 | [RatingFull](../leboncoin-spark-android/spark-ratingfull.md) |
| 0.43 | 1 | [InputPreset](../tusen-ai-naive-ui/naive-ui-inputpreset.md) |
| 0.43 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.43 | 1 | [PairPreset](../tusen-ai-naive-ui/naive-ui-pairpreset.md) |
| 0.43 | 1 | [ComponentItem](../leboncoin-spark-android/spark-catalog-componentitem.md) |
| 0.43 | 1 | [ConfiguredRebrandedIconButton](../leboncoin-spark-android/spark-catalog-configuredrebrandediconbutton.md) |
| 0.43 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.43 | 1 | [Editable](antd-editable.md) |
| 0.43 | 1 | [RangeSlider](../leboncoin-spark-android/spark-rangeslider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/color-picker/components/ColorTrigger.tsx`
- Read on 2026-12-02
- Fingerprint `837cedc56c83`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
