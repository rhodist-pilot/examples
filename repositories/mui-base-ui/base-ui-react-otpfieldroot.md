---
component: mui/base-ui#otp-field/root/OTPFieldRoot.mjs:OTPFieldRoot
name: OTPFieldRoot
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 68.32
dimensions:
  accessibility: 1
  api-design: 0.5714
  code-quality: 0.6545
  composition: 0.6
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.8572
  resilience: 0.7778
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - form-integration
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#number-field/root/NumberFieldRoot.mjs:NumberFieldRoot
  - mui/base-ui#slider/root/SliderRoot.mjs:SliderRoot
  - mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
  - mui/base-ui#toggle-group/ToggleGroup.mjs:ToggleGroup
  - mui/base-ui#checkbox/root/CheckboxRoot.mjs:CheckboxRoot
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 677e436910ee
---

# OTPFieldRoot

[← all components](../../README.md) · 68.3 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title OTPFieldRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["OTPFieldRoot"]{1.000, 1.000, 0.571, 0.214, 0.000, 0.857, 0.654, 1.000, 1.000, 0.778, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 65%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 78% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 23 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-describedby, aria-labelledby, id, autoComplete, defaultValue, value, onValueChange, onValueComplete, form, length, autoSubmit, mask, inputMode, validationType, normalizeValue, disabled, readOnly, required, name, onValueInvalid, render, className, style. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 45 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: aria-describedby, aria-labelledby, id, autoComplete, defaultValue, value, onValueChange, onValueComplete, form, length, autoSubmit, mask, inputMode, validationType, normalizeValue, disabled, readOnly, required, name, onValueInvalid, render, className, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 33% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'aria-describedby', 'aria-labelledby', 'id', 'onValueComplete', 'length', 'inputMode', 'normalizeValue', 'render', 'className', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 9 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `otp-field/root/OTPFieldRoot.mjs:56` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `otp-field/root/OTPFieldRoot.mjs:57` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `otp-field/root/OTPFieldRoot.mjs:58` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CompositeList
└─ OTPFieldRootContext.Provider  text from prop
   └─ input                      when hasValidLength is true  ·  aria-hidden="true"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CompositeList | `../../internals/composite/list/CompositeList.mjs` | _not audited_ |
| OTPFieldRootContext.Provider | `./OTPFieldRootContext.mjs` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title OTPFieldRoot
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    OTPFieldRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    NumberFieldRoot: [0.82, 0.51]
    SliderRoot: [0.54, 0.21]
    AccordionRoot: [0.35, 0.40]
    ToggleGroup: [0.28, 0.10]
    CheckboxRoot: [0.24, 0.40]
    SwitchRoot: [0.17, 0.48]
    CheckboxGroup: [0.09, 0.42]
    MenuRadioGroupPlain: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [NumberFieldRoot](base-ui-react-numberfieldroot.md) |
| 0.32 | 1 | [SliderRoot](base-ui-react-sliderroot.md) |
| 0.34 | 1 | [AccordionRoot](base-ui-react-accordionroot.md) |
| 0.35 | 1 | [ToggleGroup](base-ui-react-togglegroup.md) |
| 0.35 | 1 | [CheckboxRoot](base-ui-react-checkboxroot.md) |
| 0.36 | 1 | [SwitchRoot](base-ui-react-switchroot.md) |
| 0.36 | 1 | [CheckboxGroup](base-ui-react-checkboxgroup.md) |
| 0.37 | 1 | [MenuRadioGroupPlain](base-ui-react-menuradiogroupplain.md) |
| 0.37 | 1 | [TabsRoot](base-ui-react-tabsroot.md) |
| 0.37 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.38 | 1 | [RadioGroup](base-ui-react-radiogroup.md) |
| 0.39 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.40 | 1 | [FieldControl](base-ui-react-fieldcontrol.md) |
| 0.41 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.41 | 1 | [CollapsibleRoot](base-ui-react-collapsibleroot.md) |
| 0.41 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.41 | 1 | [NavigationMenuRoot](base-ui-react-navigationmenuroot.md) |
| 0.42 | 1 | [Checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.42 | 1 | [NzSelectSearch](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectsearch.md) |
| 0.42 | 1 | [Toggle](base-ui-react-toggle.md) |
| 0.42 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.42 | 1 | [RadioRoot](base-ui-react-radioroot.md) |
| 0.42 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.43 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.43 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.43 | 1 | [AccordionItem](base-ui-react-accordionitem.md) |
| 0.43 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.44 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.44 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.44 | 1 | [MenuPositioner](base-ui-react-menupositioner.md) |
| 0.44 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.44 | 1 | [PreviewCardPositioner](base-ui-react-previewcardpositioner.md) |
| 0.44 | 1 | [SelectPositioner](base-ui-react-selectpositioner.md) |
| 0.44 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.44 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.44 | 1 | [NavigationMenuPositioner](base-ui-react-navigationmenupositioner.md) |
| 0.45 | 1 | [PopoverPositioner](base-ui-react-popoverpositioner.md) |
| 0.45 | 1 | [ComboboxPositioner](base-ui-react-comboboxpositioner.md) |
| 0.45 | 1 | [TooltipPositioner](base-ui-react-tooltippositioner.md) |
| 0.45 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |

## Where these numbers came from

- Source: `otp-field/root/OTPFieldRoot.mjs`
- Read on 2026-12-02
- Fingerprint `677e436910ee`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
