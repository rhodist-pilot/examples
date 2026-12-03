---
component: mui/base-ui#checkbox/root/CheckboxRoot.mjs:CheckboxRoot
name: CheckboxRoot
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 66.82
dimensions:
  accessibility: 0.9063
  api-design: 0.5857
  code-quality: 0.6656
  composition: 0.6
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.8572
  resilience: 0.7222
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - form-integration
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - required-input-defaults
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#switch/root/SwitchRoot.mjs:SwitchRoot
  - mui/base-ui#radio/root/RadioRoot.mjs:RadioRoot
  - mui/base-ui#number-field/root/NumberFieldRoot.mjs:NumberFieldRoot
  - react-component/input#es/ResizableTextArea.js:ResizableTextArea
  - mui/base-ui#radio-group/RadioGroup.mjs:RadioGroup
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1503683381a3
---

# CheckboxRoot

[← all components](../../README.md) · 66.8 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title CheckboxRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["CheckboxRoot"]{0.906, 1.000, 0.586, 0.214, 0.000, 0.857, 0.666, 1.000, 1.000, 0.722, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 91% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 59%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 72% |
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
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: checked, className, defaultChecked, aria-labelledby, disabled, form, id, indeterminate, inputRef, name, onCheckedChange, parent, readOnly, render, required, uncheckedValue, value, nativeButton, style. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 66 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: checked, className, defaultChecked, aria-labelledby, disabled, form, id, indeterminate, inputRef, name, onCheckedChange, parent, readOnly, render, required, uncheckedValue, value, nativeButton, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Missing required inputs | Resilience & Error Handling | 17% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'checked', 'className', 'aria-labelledby', 'form', 'id', 'inputRef', 'render', 'uncheckedValue', 'value', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `checkbox/root/CheckboxRoot.mjs:42` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `checkbox/root/CheckboxRoot.mjs:54` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `checkbox/root/CheckboxRoot.mjs:59` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 2 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CheckboxRootContext.Provider  text from prop
├─ input                      when checked is false and groupContext is false and name is true and parent is false and uncheckedValue is provided
└─ input
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.
- (~) **input** — Rhodist could not tell what kind of element \<input> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CheckboxRootContext.Provider | `./CheckboxRootContext.mjs` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CheckboxRoot
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CheckboxRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchRoot: [0.82, 0.56]
    RadioRoot: [0.24, 0.34]
    NumberFieldRoot: [0.12, 0.58]
    ResizableTextArea: [0.11, 0.53]
    RadioGroup: [0.11, 0.10]
    Mentions: [0.09, 0.19]
    AccordionRoot: [0.08, 0.50]
    OTPFieldRoot: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.05 | 1 | [SwitchRoot](base-ui-react-switchroot.md) |
| 0.29 | 1 | [RadioRoot](base-ui-react-radioroot.md) |
| 0.34 | 1 | [NumberFieldRoot](base-ui-react-numberfieldroot.md) |
| 0.34 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.34 | 1 | [RadioGroup](base-ui-react-radiogroup.md) |
| 0.35 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.35 | 1 | [AccordionRoot](base-ui-react-accordionroot.md) |
| 0.35 | 1 | [OTPFieldRoot](base-ui-react-otpfieldroot.md) |
| 0.35 | 1 | [ToggleGroup](base-ui-react-togglegroup.md) |
| 0.35 | 1 | [Checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.37 | 1 | [CheckboxGroup](base-ui-react-checkboxgroup.md) |
| 0.37 | 1 | [SliderRoot](base-ui-react-sliderroot.md) |
| 0.37 | 1 | [MenuRadioGroupPlain](base-ui-react-menuradiogroupplain.md) |
| 0.38 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.38 | 1 | [TabsRoot](base-ui-react-tabsroot.md) |
| 0.38 | 1 | [CollapsibleRoot](base-ui-react-collapsibleroot.md) |
| 0.39 | 1 | [Toggle](base-ui-react-toggle.md) |
| 0.39 | 1 | [MenuPositioner](base-ui-react-menupositioner.md) |
| 0.40 | 1 | [PinInput](../huntabyte-bits-ui/bits-ui-pininput.md) |
| 0.40 | 1 | [ComboboxPositioner](base-ui-react-comboboxpositioner.md) |
| 0.40 | 1 | [PopoverPositioner](base-ui-react-popoverpositioner.md) |
| 0.40 | 1 | [SelectPositioner](base-ui-react-selectpositioner.md) |
| 0.40 | 1 | [NavigationMenuPositioner](base-ui-react-navigationmenupositioner.md) |
| 0.40 | 1 | [PreviewCardPositioner](base-ui-react-previewcardpositioner.md) |
| 0.40 | 1 | [TooltipPositioner](base-ui-react-tooltippositioner.md) |
| 0.40 | 1 | [AccordionItem](base-ui-react-accordionitem.md) |
| 0.40 | 1 | [ComboboxInput](../huntabyte-bits-ui/bits-ui-comboboxinput.md) |
| 0.40 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.40 | 1 | [SelectItem](base-ui-react-selectitem.md) |
| 0.41 | 1 | [FieldControl](base-ui-react-fieldcontrol.md) |
| 0.41 | 1 | [Placeholder](../react-component-tour/rc-component-tour-placeholder.md) |
| 0.41 | 2 | [MeterRoot](base-ui-react-meterroot.md), [ProgressRoot](base-ui-react-progressroot.md) |
| 0.41 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.41 | 1 | [CommandInput](../huntabyte-bits-ui/bits-ui-commandinput.md) |
| 0.41 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.41 | 1 | [NavigationMenuRoot](base-ui-react-navigationmenuroot.md) |
| 0.41 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.41 | 1 | [MenuPopupPlain](base-ui-react-menupopupplain.md) |
| 0.41 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `checkbox/root/CheckboxRoot.mjs`
- Read on 2026-12-02
- Fingerprint `1503683381a3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
