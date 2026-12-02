---
component: ant-design/ant-design#components/splitter/SplitBar.tsx:SplitBar
name: SplitBar
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 72.28
dimensions:
  accessibility: 0.8636
  api-design: 0.5714
  code-quality: 0.7513
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: 0.6
  performance: 0.5
  resilience: 0.8333
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - semantic-elements
  - simple-functions
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/splitter/splitter-bar.component.ts:NzSplitterBar
  - NG-ZORRO/ng-zorro-antd#components/date-picker/calendar-footer.component.ts:CalendarFooter
  - ant-design/ant-design#components/popconfirm/PurePanel.tsx:Overlay
  - shoelace-style/webawesome#packages/webawesome/src/components/zoomable-frame/zoomable-frame.ts:WaZoomableFrame
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/CheckboxConfigurator.kt:ConfigedCheckbox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 12480aaddecb
---

# SplitBar

[← all components](../../README.md) · 72.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SplitBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SplitBar"]{0.864, 1.000, 0.571, 0.143, 0.769, 0.500, 0.751, 1.000, 0.600, 0.833, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 · 1 could not be checked | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 57%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 75% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 60% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 83% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 24 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: index, active, draggerStyle, draggerClassName, prefixCls, rootPrefixCls, resizable, startCollapsible, endCollapsible, draggerIcon, collapsibleIcon, showStartCollapsibleIcon, showEndCollapsibleIcon, onDraggerDoubleClick, onOffsetStart, onOffsetUpdate, onOffsetEnd, onCollapse, vertical, ariaNow, ariaMin, ariaMax, lazy, containerSize. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 34 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/splitter/SplitBar.tsx:186` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'onOffsetEnd', 'onOffsetUpdate', 'handleLazyEnd', and 'handleLazyMove' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 3 deep: 2 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div         text from computed
├─ div      when lazy is true
├─ div      text from computed  ·  role="separator"  ·  aria-disabled="(dynamic)"  ·  aria-orientation="(dynamic)"  ·  aria-valuenow="(dynamic)"  ·  aria-valuemin="(dynamic)"  ·  aria-valuemax="(dynamic)"
│  └─ div   text from prop  ·  when draggerIcon is provided
├─ div      when startCollapsible is true  ·  onKeyDown  ·  role="button"  ·  aria-label="(dynamic)"
│  └─ span  text from prop
└─ div      when endCollapsible is true  ·  onKeyDown  ·  role="button"  ·  aria-label="(dynamic)"
   └─ span  text from prop
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SplitBar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SplitBar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSplitterBar: [0.82, 0.54]
    CalendarFooter: [0.33, 0.85]
    Overlay: [0.22, 0.35]
    WaZoomableFrame: [0.21, 0.72]
    ConfigedCheckbox: [0.09, 0.43]
    Chip: [0.08, 0.74]
    Banner · fixture/feature-rhodist-ignore: [0.08, 0.90]
    ConfiguredIconButton: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.48 | 1 | [NzSplitterBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterbar.md) |
| 0.53 | 1 | [CalendarFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-calendarfooter.md) |
| 0.54 | 1 | [Overlay](antd-components-popconfirm-purepanel-overlay.md) |
| 0.54 | 1 | [WaZoomableFrame](../shoelace-style-webawesome/awesome-me-webawesome-wazoomableframe.md) |
| 0.56 | 1 | [ConfigedCheckbox](../leboncoin-spark-android/spark-catalog-configedcheckbox.md) |
| 0.56 | 1 | [Chip](../acme-design-system/fixture-feature-npm-peers-chip.md) |
| 0.56 | 1 | [Banner · @fixture/feature-rhodist-ignore](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.56 | 1 | [ConfiguredIconButton](../leboncoin-spark-android/spark-catalog-configurediconbutton.md) |
| 0.56 | 1 | [CopyBtn](antd-copybtn.md) |
| 0.56 | 1 | [ColorInput](antd-colorinput.md) |
| 0.56 | 1 | [CheckboxStates](../leboncoin-spark-android/spark-checkboxstates.md) |
| 0.56 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.56 | 1 | [ConfiguredButton](../leboncoin-spark-android/spark-catalog-configuredbutton.md) |
| 0.56 | 1 | [Alert](../acme-design-system/fixture-feature-vue-jsx-alert.md) |
| 0.57 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.57 | 1 | [CalendarHeader](antd-calendarheader.md) |
| 0.57 | 1 | [TableColumnHeader](../leboncoin-spark-web/spark-ui-components-tablecolumnheader.md) |
| 0.57 | 1 | [Editable](antd-editable.md) |
| 0.57 | 1 | [DocPageHeader](../huntabyte-bits-ui/docs-docpageheader.md) |
| 0.57 | 1 | [Banner · @fixture/feature-markdown-outliers](../acme-design-system/fixture-feature-markdown-outliers-banner.md) |
| 0.57 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.57 | 1 | [SparkUISlider](../leboncoin-spark-ios/spark-sparkuislider.md) |
| 0.57 | 1 | [ConfiguratorComponentMenu](../leboncoin-spark-android/spark-catalog-configuratorcomponentmenu.md) |
| 0.57 | 1 | [ColorTrigger](antd-colortrigger.md) |
| 0.57 | 1 | [Progress](antd-components-image-progress-progress.md) |
| 0.58 | 1 | [NzPaginationItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) |
| 0.58 | 1 | [Home](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.58 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.58 | 1 | [BackTop](antd-components-back-top-index-backtop.md) |
| 0.58 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.58 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.58 | 1 | [IconButton](../leboncoin-spark-android/spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.58 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.58 | 1 | [CloseIconButton](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-chips-chip-46e1f63c-closeiconbutton.md) |
| 0.58 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.58 | 1 | [Tag](../acme-design-system/fixture-feature-unshipped-demo-tag.md) |
| 0.58 | 1 | [Toast](../acme-design-system/fixture-feature-vue-imported-props-toast.md) |
| 0.58 | 1 | [ButtonToggle](../leboncoin-spark-android/spark-catalog-buttontoggle.md) |
| 0.58 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.58 | 1 | [DateHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-dateheader.md) |

## Where these numbers came from

- Source: `components/splitter/SplitBar.tsx`
- Read on 2026-12-02
- Fingerprint `12480aaddecb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
