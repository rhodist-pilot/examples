---
component: NG-ZORRO/ng-zorro-antd#components/date-picker/inner-popup.component.ts:InnerPopup
name: InnerPopup
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@wenqi73"
ownerSource: codeowners
version: 22.2.1
score: 66.02
dimensions:
  accessibility: null
  api-design: 0.575
  code-quality: 0.925
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.337
  resilience: 0.3125
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 20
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
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-picker.component.ts:NgAntdColorPicker
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/slider.component.ts:Slider
  - ant-design/ant-design#components/color-picker/components/ColorPresets.tsx:ColorPresets
  - ant-design/ant-design#components/upload/UploadList/ListItem.tsx:ListItem
  - ant-design/ant-design#components/transfer/Actions.tsx:Transfer.Operation
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 90d52d1232c3
---

# InnerPopup

[← all components](../../README.md) · 66.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@wenqi73](https://github.com/wenqi73) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title InnerPopup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["InnerPopup"]{1.000, 0.575, 0.000, 0.831, 0.337, 0.925, 1.000, 0.000, 0.313, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 57%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 5 | 34%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 93% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 31%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: showWeek / showTimePicker. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: activeDate, endPanelMode, panelMode, showWeek, locale, showTimePicker, timeOptions, disabledDate, dateRender, selectedValue, hoverValue, value, partType, format, onPanelChange, onHeaderChange, onSelectDate, onSelectTime, onCellHover. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 257081 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 36960 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

18 elements, nested 4 deep: 0 interactive, 11 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
│  ├─ decade-header      when panelMode is 'decade'
│  ├─ div                when panelMode is 'decade'
│  │  └─ decade-table
│  ├─ year-header        when panelMode is not 'decade' and panelMode is 'year'
│  ├─ div                when panelMode is not 'decade' and panelMode is 'year'
│  │  └─ year-table
│  ├─ month-header       when panelMode is not 'decade' and panelMode is not 'year' and panelMode is 'month'
│  ├─ div                when panelMode is not 'decade' and panelMode is not 'year' and panelMode is 'month'
│  │  └─ month-table
│  ├─ quarter-header     when panelMode is not 'decade' and panelMode is not 'year' and panelMode is not 'month' and panelMode is 'quarter'
│  ├─ div                when panelMode is not 'decade' and panelMode is not 'year' and panelMode is not 'month' and panelMode is 'quarter'
│  │  └─ quarter-table
│  ├─ date-header        when panelMode is not 'decade' and panelMode is not 'year' and panelMode is not 'month' and panelMode is not 'quarter'
│  └─ div                when panelMode is not 'decade' and panelMode is not 'year' and panelMode is not 'month' and panelMode is not 'quarter'
│     └─ date-table
└─ nz-time-picker-panel  when showTimePicker is true and timeOptions is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **decade-header** — Rhodist could not tell what kind of element \<decade-header> is.
- (~) **decade-table** — Rhodist could not tell what kind of element \<decade-table> is.
- (~) **year-header** — Rhodist could not tell what kind of element \<year-header> is.
- (~) **year-table** — Rhodist could not tell what kind of element \<year-table> is.
- (~) **month-header** — Rhodist could not tell what kind of element \<month-header> is.
- (~) **month-table** — Rhodist could not tell what kind of element \<month-table> is.
- (~) **quarter-header** — Rhodist could not tell what kind of element \<quarter-header> is.
- (~) **quarter-table** — Rhodist could not tell what kind of element \<quarter-table> is.
- (~) **date-header** — Rhodist could not tell what kind of element \<date-header> is.
- (~) **date-table** — Rhodist could not tell what kind of element \<date-table> is.
- (~) **nz-time-picker-panel** — Rhodist could not tell what kind of element \<nz-time-picker-panel> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title InnerPopup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    InnerPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    NgAntdColorPicker: [0.82, 0.63]
    Slider: [0.73, 0.30]
    ColorPresets: [0.49, 0.10]
    ListItem: [0.24, 0.11]
    Transfer.Operation: [0.20, 0.69]
    TransferListItem · naive-ui: [0.14, 0.47]
    NgAntdColorPreset: [0.09, 0.62]
    NzOptionItem: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.44 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.44 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.46 | 1 | [ColorPresets](../ant-design-ant-design/antd-colorpresets.md) |
| 0.48 | 1 | [ListItem](../ant-design-ant-design/antd-components-upload-uploadlist-listitem-listitem.md) |
| 0.49 | 1 | [Transfer.Operation](../ant-design-ant-design/antd-transfer-operation.md) |
| 0.49 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.49 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.49 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.50 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.50 | 1 | [DateRangePopup](ng-zorro-antd-daterangepopup.md) |
| 0.50 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.51 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.51 | 1 | [GradientColorSlider](../ant-design-ant-design/antd-gradientcolorslider.md) |
| 0.51 | 1 | [ColorInput · antd](../ant-design-ant-design/antd-colorinput.md) |
| 0.51 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.51 | 1 | [ColorTrigger](../ant-design-ant-design/antd-colortrigger.md) |
| 0.51 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.51 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.52 | 1 | [Drawer](../ant-design-ant-design/antd-drawer.md) |
| 0.52 | 1 | [PanelHeader](../tusen-ai-naive-ui/naive-ui-panelheader.md) |
| 0.52 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.52 | 1 | [ColorPickerTrigger](../tusen-ai-naive-ui/naive-ui-colorpickertrigger.md) |
| 0.52 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.52 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.52 | 1 | [FilterSearch](../ant-design-ant-design/antd-filtersearch.md) |
| 0.52 | 1 | [ColorInput · naive-ui](../tusen-ai-naive-ui/naive-ui-colorinput.md) |
| 0.52 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.52 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.52 | 1 | [Pagination](../ant-design-ant-design/antd-pagination.md) |
| 0.52 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.52 | 1 | [Statistic](../tusen-ai-naive-ui/naive-ui-statistic.md) |
| 0.52 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.53 | 1 | [PairPreset](../tusen-ai-naive-ui/naive-ui-pairpreset.md) |
| 0.53 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.53 | 1 | [InputPreset](../tusen-ai-naive-ui/naive-ui-inputpreset.md) |
| 0.53 | 5 | [IconToggleButtonContrast](../leboncoin-spark-android/spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](../leboncoin-spark-android/spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](../leboncoin-spark-android/spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](../leboncoin-spark-android/spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](../leboncoin-spark-android/spark-icontogglebuttontinted.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/date-picker/inner-popup.component.ts`
- Read on 2026-12-02
- Fingerprint `90d52d1232c3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
