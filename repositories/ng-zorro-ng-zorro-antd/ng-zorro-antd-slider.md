---
component: NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/slider.component.ts:Slider
name: Slider
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 60.97
dimensions:
  accessibility: null
  api-design: 0.9286
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.8333
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - input-documentation
  - pluralization
  - ssr-compatibility
  - state-coverage
  - test-existence
  - tree-shakability
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-picker.component.ts:NgAntdColorPicker
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/picker.component.ts:Picker
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-preset.component.ts:NgAntdColorPreset
  - ant-design/ant-design#components/color-picker/components/ColorPresets.tsx:ColorPresets
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/selection.component.ts:NzTableSelection
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0eaec31b0a20
---

# Slider

[← all components](../../README.md) · 61.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Slider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Slider"]{1.000, 0.929, 0.000, 0.000, 0.833, 1.000, 1.000, 0.000, 0.500, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 93% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 83% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: gradientColors, direction, type, color, value, disabled, onNzOnChange, onNzOnChangeComplete. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
color-slider
└─ div
   ├─ div
   │  └─ color-handler
   └─ color-gradient
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **color-slider** — Rhodist could not tell what kind of element \<color-slider> is.
- (~) **color-handler** — Rhodist could not tell what kind of element \<color-handler> is.
- (~) **color-gradient** — Rhodist could not tell what kind of element \<color-gradient> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Slider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Slider: [0.93, 0.50] radius: 8, color: #1a7f37
    NgAntdColorPicker: [0.82, 0.76]
    Picker: [0.42, 0.72]
    NgAntdColorPreset: [0.33, 0.76]
    ColorPresets: [0.21, 0.34]
    NzTableSelection: [0.12, 0.72]
    NzTableInnerDefault: [0.11, 0.80]
    NzColorBlock: [0.11, 0.90]
    Form.ErrorList: [0.08, 0.87]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.31 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.33 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.37 | 1 | [ColorPresets](../ant-design-ant-design/antd-colorpresets.md) |
| 0.39 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.40 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.40 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.41 | 1 | [Form.ErrorList](../ant-design-ant-design/antd-form-errorlist.md) |
| 0.41 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.41 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.41 | 1 | [InputField](../leboncoin-spark-web/spark-inputfield.md) |
| 0.41 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.41 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.41 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.41 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.42 | 1 | [NzThSelection](ng-zorro-antd-nzthselection.md) |
| 0.42 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.42 | 1 | [NzResizeHandles](ng-zorro-antd-nzresizehandles.md) |
| 0.42 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.42 | 1 | [NzSelectSearch](ng-zorro-antd-nzselectsearch.md) |
| 0.42 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.42 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.42 | 1 | [NzSubmenuInlineChild](ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.42 | 1 | [DropdownMultipleField](../leboncoin-spark-web/spark-dropdownmultiplefield.md) |
| 0.42 | 1 | [ColorInputUnit](../tusen-ai-naive-ui/naive-ui-colorinputunit.md) |
| 0.42 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.42 | 1 | [GradientColorSlider](../ant-design-ant-design/antd-gradientcolorslider.md) |
| 0.42 | 1 | [InputPreset](../tusen-ai-naive-ui/naive-ui-inputpreset.md) |
| 0.42 | 1 | [PairPreset](../tusen-ai-naive-ui/naive-ui-pairpreset.md) |
| 0.42 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.42 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.43 | 1 | [Transfer.Operation](../ant-design-ant-design/antd-transfer-operation.md) |
| 0.43 | 5 | [IconToggleButtonContrast](../leboncoin-spark-android/spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](../leboncoin-spark-android/spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](../leboncoin-spark-android/spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](../leboncoin-spark-android/spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](../leboncoin-spark-android/spark-icontogglebuttontinted.md) |
| 0.43 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.43 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.43 | 1 | [ColorPickerTrigger](../tusen-ai-naive-ui/naive-ui-colorpickertrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/color-picker/src/components/slider.component.ts`
- Read on 2026-12-02
- Fingerprint `0eaec31b0a20`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
