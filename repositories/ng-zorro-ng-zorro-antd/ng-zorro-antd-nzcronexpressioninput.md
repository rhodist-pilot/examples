---
component: NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-input.component.ts:NzCronExpressionInput
name: NzCronExpressionInput
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 67.72
dimensions:
  accessibility: 0.5625
  api-design: 0.8571
  code-quality: 0.9167
  composition: 0.6
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 1
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - form-field-name
  - form-integration
  - import-hygiene
  - input-documentation
  - interaction-tests
  - labels-from-page
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/header/searchbar.component.ts:Searchbar
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-block.component.ts:NgAntdColorBlock
  - ant-design/ant-design#components/color-picker/components/ColorInput.tsx:ColorInput
  - ant-design/ant-design#components/color-picker/components/ColorHsbInput.tsx:ColorHsbInput
  - ant-design/ant-design#components/color-picker/components/ColorRgbInput.tsx:ColorRgbInput
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 43cac59bb41b
---

# NzCronExpressionInput

[← all components](../../README.md) · 67.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCronExpressionInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCronExpressionInput"]{0.563, 1.000, 0.857, 0.000, 0.308, 0.595, 0.917, 1.000, 1.000, 0.600, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 56%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, label, disabled, onFocusEffect, onBlurEffect, onGetValue. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 112349 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ input  onFocus onBlur
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCronExpressionInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCronExpressionInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Searchbar: [0.82, 0.47]
    NgAntdColorBlock: [0.34, 0.45]
    ColorInput: [0.25, 0.12]
    ColorHsbInput +1 tied: [0.24, 0.27]
    SlotTextArea: [0.20, 0.34]
    NzRateItem: [0.18, 0.54]
    ColorPreview: [0.16, 0.32]
    RatingInput: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [Searchbar](ng-zorro-antd-searchbar.md) |
| 0.40 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.41 | 1 | [ColorInput](../ant-design-ant-design/antd-colorinput.md) |
| 0.41 | 2 | [ColorHsbInput](../ant-design-ant-design/antd-colorhsbinput.md), [ColorRgbInput](../ant-design-ant-design/antd-colorrgbinput.md) |
| 0.41 | 1 | [SlotTextArea](../ant-design-x/ant-design-x-slottextarea.md) |
| 0.42 | 1 | [NzRateItem](ng-zorro-antd-nzrateitem.md) |
| 0.42 | 1 | [ColorPreview](../tusen-ai-naive-ui/naive-ui-colorpreview.md) |
| 0.42 | 1 | [RatingInput](../leboncoin-spark-android/spark-ratinginput.md) |
| 0.43 | 1 | [ButtonToggle](../leboncoin-spark-android/spark-catalog-buttontoggle.md) |
| 0.43 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.43 | 1 | [SegmentWrapper](../leboncoin-spark-android/spark-segmentwrapper.md) |
| 0.43 | 1 | [DatePicker](../tusen-ai-naive-ui/naive-ui-datepicker.md) |
| 0.43 | 1 | [InputPreset](../tusen-ai-naive-ui/naive-ui-inputpreset.md) |
| 0.43 | 1 | [ColorPickerTrigger](../tusen-ai-naive-ui/naive-ui-colorpickertrigger.md) |
| 0.43 | 1 | [PairPreset](../tusen-ai-naive-ui/naive-ui-pairpreset.md) |
| 0.43 | 1 | [FilterSearch](../ant-design-ant-design/antd-filtersearch.md) |
| 0.43 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.43 | 1 | [NzSelectSearch](ng-zorro-antd-nzselectsearch.md) |
| 0.43 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.43 | 2 | [Checkbox](../leboncoin-spark-android/spark-checkbox.md), [Standalone · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.43 | 1 | [FocusDetector](../tusen-ai-naive-ui/naive-ui-focusdetector.md) |
| 0.43 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.44 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.44 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.44 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.44 | 1 | [TransferFilter](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) |
| 0.44 | 1 | [ConfiguredRating](../leboncoin-spark-android/spark-catalog-configuredrating.md) |
| 0.44 | 1 | [IconButton · spark](../leboncoin-spark-android/spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.44 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.44 | 1 | [Datetimerange](../tusen-ai-naive-ui/naive-ui-datetimerange.md) |
| 0.44 | 1 | [Badge](../tusen-ai-naive-ui/naive-ui-badge.md) |
| 0.44 | 1 | [IconButton · spark](../leboncoin-spark-android/spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.44 | 2 | [RadioButton](../leboncoin-spark-android/spark-radiobutton.md), [Standalone · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.44 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.44 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.44 | 1 | [ToggleBar](../tusen-ai-naive-ui/naive-ui-togglebar.md) |
| 0.44 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/cron-expression/cron-expression-input.component.ts`
- Read on 2026-12-02
- Fingerprint `43cac59bb41b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
