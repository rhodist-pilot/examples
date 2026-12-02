---
component: leboncoin/spark-web#e2e/components/form/fields/InputField.tsx:InputField
name: InputField
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 50.68
dimensions:
  accessibility: 0.5
  api-design: 0.7143
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.2972
  documentation: 0.0714
  i18n: 0
  performance: 0.8791
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - license-compatibility
  - null-tolerance
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/components/form/fields/DropdownField.tsx:DropdownField
  - mui/base-ui#tabs/root/TabsRoot.mjs:TabsRoot
  - mui/base-ui#menu/radio-group/MenuRadioGroup.mjs:MenuRadioGroupPlain
  - mui/base-ui#checkbox-group/CheckboxGroup.mjs:CheckboxGroup
  - mui/base-ui#toggle-group/ToggleGroup.mjs:ToggleGroup
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3cfb9287492f
---

# InputField

[← all components](../../README.md) · 50.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title InputField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["InputField"]{0.500, 1.000, 0.714, 0.071, 0.000, 0.879, 0.947, 0.297, 0.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 | 88% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue, value, onValueChange. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
FormField
├─ FormField.Label         name "Name"
├─ Input
└─ FormField.ErrorMessage  name "This field is invalid"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **FormField.Label** — Text written directly into the component, not through translation.
- (!) **Input** — Interactive, with no accessible name.
- (i) **FormField.ErrorMessage** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| FormField | `@spark-ui/components/form-field` | _not audited_ |
| [FormField.ErrorMessage](spark-ui-components-formfield-errormessage.md) | `@spark-ui/components/form-field` | 76.6 |
| [FormField.Label](spark-ui-components-formfield-label.md) | `@spark-ui/components/form-field` | 82.0 |
| Input | `@spark-ui/components/input` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title InputField
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    InputField: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownField: [0.82, 0.48]
    TabsRoot: [0.35, 0.86]
    MenuRadioGroupPlain: [0.25, 0.90]
    CheckboxGroup: [0.14, 0.90]
    ToggleGroup: [0.13, 0.80]
    Equation: [0.10, 0.77]
    MenuCheckboxItem: [0.09, 0.84]
    ColorAlphaInput +1 tied: [0.08, 0.75]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [DropdownField](spark-dropdownfield.md) |
| 0.25 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.27 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.28 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.28 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.29 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.29 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.29 | 2 | [ColorAlphaInput](../ant-design-ant-design/antd-coloralphainput.md), [ColorHexInput](../ant-design-ant-design/antd-colorhexinput.md) |
| 0.30 | 1 | [DropdownMultipleField](spark-dropdownmultiplefield.md) |
| 0.31 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.31 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.31 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.31 | 1 | [ButtonGroup](../rhodist-pilot-primitives/repo-ssr-testing-buttongroup.md) |
| 0.31 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.31 | 1 | [NzCountdown](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) |
| 0.31 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |
| 0.31 | 1 | [ColorInputUnit](../tusen-ai-naive-ui/naive-ui-colorinputunit.md) |
| 0.32 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.32 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.32 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.32 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.32 | 1 | [Table.Cell](spark-ui-components-table-cell.md) |
| 0.32 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.32 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.32 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |
| 0.32 | 1 | [BaseAnchor](../tusen-ai-naive-ui/naive-ui-baseanchor.md) |
| 0.32 | 1 | [Progress.Track](spark-ui-components-progress-track.md) |
| 0.32 | 1 | [Form.Provider](../ant-design-ant-design/antd-form-provider.md) |
| 0.32 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.32 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.32 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.32 | 1 | [SelectProvider](spark-ui-components-selectprovider.md) |
| 0.32 | 5 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md), [Dialog.Portal](spark-ui-components-dialog-portal.md), [Drawer.Portal](spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](spark-ui-components-inputgroup-trailingicon.md) |
| 0.32 | 1 | [SelectHiddenInput](../huntabyte-bits-ui/bits-ui-selecthiddeninput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `e2e/components/form/fields/InputField.tsx`
- Read on 2026-12-02
- Fingerprint `3cfb9287492f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
