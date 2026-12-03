---
component: NG-ZORRO/ng-zorro-antd#components/select/select-search.component.ts:NzSelectSearch
name: NzSelectSearch
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 68.29
dimensions:
  accessibility: 0.5625
  api-design: 0.7381
  code-quality: 0.9167
  composition: 0.8
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 1
  security: 1
  testing: 0.3692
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
  - import-hygiene
  - input-documentation
  - interaction-tests
  - labels-from-page
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#e2e/components/form/fields/InputField.tsx:InputField
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/slider/RangeSlider.kt:RangeSlider
  - NG-ZORRO/ng-zorro-antd#components/select/select-item.component.ts:NzSelectItem
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-simple.component.ts:NzPaginationSimple
  - mui/base-ui#toggle-group/ToggleGroup.mjs:ToggleGroup
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: "641590257169"
---

# NzSelectSearch

[← all components](../../README.md) · 68.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSelectSearch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSelectSearch"]{0.563, 1.000, 0.738, 0.000, 0.369, 0.595, 0.917, 1.000, 1.000, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 56%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 74% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 37%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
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
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, disabled, mirrorSync, showInput, focusTrigger, value, autofocus, onValueChange, onIsComposingChange. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Typed inputs | API Design | 33% | Every input declares its type. | Add types to every public input. Untyped: disabled, mirrorSync, showInput, focusTrigger, value, autofocus. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 56% | The component delivers 79.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-select-search
├─ input
└─ span           when mirrorSync is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-select-search** — Rhodist could not tell what kind of element \<nz-select-search> is.
- (!) **input** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSelectSearch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSelectSearch: [0.93, 0.50] radius: 8, color: #1a7f37
    InputField: [0.82, 0.12]
    RangeSlider: [0.45, 0.90]
    NzSelectItem: [0.44, 0.49]
    NzPaginationSimple: [0.39, 0.57]
    ToggleGroup: [0.30, 0.37]
    CustomStepper: [0.27, 0.58]
    TabsRoot: [0.24, 0.42]
    MenuRadioGroupPlain: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [InputField](../leboncoin-spark-web/spark-inputfield.md) |
| 0.39 | 1 | [RangeSlider](../leboncoin-spark-android/spark-rangeslider.md) |
| 0.39 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.40 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.40 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.40 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.41 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.41 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.41 | 1 | [Nudger](../leboncoin-spark-android/spark-nudger.md) |
| 0.41 | 1 | [Transfer.Search](../ant-design-ant-design/antd-transfer-search.md) |
| 0.41 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.42 | 1 | [Checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.42 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.42 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.42 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |
| 0.42 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.42 | 1 | [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) |
| 0.42 | 2 | [ColorAlphaInput](../ant-design-ant-design/antd-coloralphainput.md), [ColorHexInput](../ant-design-ant-design/antd-colorhexinput.md) |
| 0.42 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.42 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.42 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.42 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.42 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.42 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.43 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.43 | 1 | [Combobox.Input](../leboncoin-spark-web/spark-ui-components-combobox-input.md) |
| 0.43 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.43 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.43 | 1 | [NzCronExpressionInput](ng-zorro-antd-nzcronexpressioninput.md) |
| 0.43 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.43 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.43 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.43 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.43 | 1 | [NzInputOtp](ng-zorro-antd-nzinputotp.md) |
| 0.43 | 1 | [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) |
| 0.43 | 4 | [IconToggleButtonContrast](../leboncoin-spark-android/spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](../leboncoin-spark-android/spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](../leboncoin-spark-android/spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](../leboncoin-spark-android/spark-icontogglebuttonoutlined.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/select/select-search.component.ts`
- Read on 2026-12-02
- Fingerprint `641590257169`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
