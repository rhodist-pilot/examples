---
component: tailwindlabs/headlessui#playgrounds/react/components/input.tsx:Input
name: Input
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 53.33
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 1
  composition: 0.6
  dependencies: 0.3708
  documentation: 0
  i18n: null
  performance: 0
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - form-integration
  - input-documentation
  - no-known-vulnerabilities
  - required-input-defaults
  - small-dependency-tree
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - umijs/dumi#theme-default/slots/SearchBar/Input.js:Input
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/hidden-input.svelte:HiddenInput
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/UIKit/TextFieldUIView.swift:TextFieldUIView
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextEditor/View/UIKit/TextEditorUIView.swift:TextEditorUIView
  - ant-design/ant-design#components/steps/index.tsx:Steps
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7f95712c4774
---

# Input

[← all components](../../README.md) · 53.3 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Input"]{1.000, 1.000, 0.500, 0.000, 0.000, 0.000, 1.000, 0.371, 0.000, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 1 could not be checked | 37%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 15 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: className. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 23% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 123 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
input
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Input · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Input · dumi: [0.82, 0.71]
    HiddenInput: [0.55, 0.71]
    TextFieldUIView: [0.45, 0.78]
    TextEditorUIView: [0.29, 0.90]
    Steps: [0.28, 0.67]
    Button · playground-react: [0.23, 0.51]
    OneTimePasswordFieldHiddenInput: [0.08, 0.68]
    IconButtonBellShakeScenario: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |
| 0.21 | 1 | [HiddenInput](../huntabyte-bits-ui/bits-ui-hiddeninput.md) |
| 0.22 | 1 | [TextFieldUIView](../leboncoin-spark-ios/spark-textfielduiview.md) |
| 0.23 | 1 | [TextEditorUIView](../leboncoin-spark-ios/spark-texteditoruiview.md) |
| 0.23 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.24 | 1 | [Button · playground-react](playground-react-button.md) |
| 0.25 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.25 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.26 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.26 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.26 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.26 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.27 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.27 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.27 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.27 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.27 | 1 | [A](../huntabyte-bits-ui/docs-a.md) |
| 0.27 | 1 | [CloseButton](headlessui-react-closebutton.md) |
| 0.28 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.28 | 1 | [MobileLink](../huntabyte-bits-ui/docs-mobilelink.md) |
| 0.28 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.28 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.28 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.28 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.28 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |
| 0.28 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.28 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.28 | 1 | [SteppedSlider](../leboncoin-spark-ios/spark-steppedslider.md) |
| 0.28 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.29 | 1 | [TextFieldMandatoryWithHelper](../leboncoin-spark-android/spark-catalog-textfieldmandatorywithhelper.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/react/components/input.tsx`
- Read on 2026-12-02
- Fingerprint `7f95712c4774`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
