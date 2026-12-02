---
component: NG-ZORRO/ng-zorro-antd#components/date-picker/date-range-popup.component.ts:DateRangePopup
name: DateRangePopup
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@wenqi73"
ownerSource: codeowners
version: 22.2.1
score: 73.64
dimensions:
  accessibility: 1
  api-design: 0.6896
  code-quality: 0.7785
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.337
  resilience: 0.1818
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 23
failing:
  - boolean-input-hygiene
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - pluralization
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/select/select-top-control.component.ts:NzSelectTopControl
  - NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
  - NG-ZORRO/ng-zorro-antd#components/calendar/calendar-header.component.ts:NzCalendarHeader
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-preview.component.ts:NzCronExpressionPreview
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c9929309e462
---

# DateRangePopup

[← all components](../../README.md) · 73.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@wenqi73](https://github.com/wenqi73) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title DateRangePopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["DateRangePopup"]{1.000, 1.000, 0.690, 0.000, 0.831, 0.337, 0.778, 1.000, 0.800, 0.182, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 69%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 5 | 34%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 78% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 4 | 18%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isRange, inline, showWeek, locale, disabledDate, disabledTime, showToday, showNow, showTime, extraFooter, ranges, dateRender, panelMode, defaultPickerValue, dir, format, onPanelModeChange, onCalendarChange, onResultOk. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 288578 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 41289 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Complexity | Code Quality | 40% | No function in the component is too complex to follow. | The most complex function scores 22 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Missing optional inputs | Resilience & Error Handling | 45% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Boolean inputs | API Design | 67% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: showWeek / showToday / showNow. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 3 deep: 1 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div              when isRange is true
├─ div
└─ div
   └─ div
div              when isRange is false
└─ div
div              conditionally
└─ inner-popup
calendar-footer  when hasFooter is true
li               conditionally
└─ span          text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **inner-popup** — Rhodist could not tell what kind of element \<inner-popup> is.
- (~) **calendar-footer** — Rhodist could not tell what kind of element \<calendar-footer> is.
- (!) **li** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title DateRangePopup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DateRangePopup: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCascaderOption: [0.82, 0.50]
    NzSelectTopControl: [0.48, 0.18]
    NzOptionItem: [0.28, 0.18]
    NzCalendarHeader: [0.23, 0.10]
    NzCronExpressionPreview: [0.15, 0.32]
    InnerPopup: [0.10, 0.24]
    Statistic: [0.09, 0.29]
    TransferListItem · naive-ui: [0.08, 0.21]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.47 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.48 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.49 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.50 | 1 | [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) |
| 0.50 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.50 | 1 | [InnerPopup](ng-zorro-antd-innerpopup.md) |
| 0.50 | 1 | [Statistic](../tusen-ai-naive-ui/naive-ui-statistic.md) |
| 0.50 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.51 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.51 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.51 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.51 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.51 | 1 | [ColorSelector](../leboncoin-spark-android/spark-catalog-colorselector.md) |
| 0.51 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.51 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.52 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.52 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.52 | 1 | [FixedWidgets](ng-zorro-antd-fixedwidgets.md) |
| 0.52 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.52 | 1 | [Transfer.Operation](../ant-design-ant-design/antd-transfer-operation.md) |
| 0.52 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.52 | 1 | [ColorInput](../ant-design-ant-design/antd-colorinput.md) |
| 0.52 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.52 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.52 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.52 | 1 | [PanelHeader](../tusen-ai-naive-ui/naive-ui-panelheader.md) |
| 0.52 | 1 | [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) |
| 0.52 | 1 | [NzRateItem](ng-zorro-antd-nzrateitem.md) |
| 0.52 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.52 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.52 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.52 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.52 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.53 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.53 | 1 | [ListItem](../ant-design-ant-design/antd-components-upload-uploadlist-listitem-listitem.md) |
| 0.53 | 1 | [ColorTrigger](../ant-design-ant-design/antd-colortrigger.md) |
| 0.53 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.53 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.53 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.53 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |

## Where these numbers came from

- Source: `components/date-picker/date-range-popup.component.ts`
- Read on 2026-12-02
- Fingerprint `c9929309e462`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
