---
component: mui/base-ui#navigation-menu/root/NavigationMenuRoot.mjs:NavigationMenuRoot
name: NavigationMenuRoot
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 66.57
dimensions:
  accessibility: null
  api-design: 0.7143
  code-quality: 0.7292
  composition: 0.375
  dependencies: 1
  documentation: 0.4286
  i18n: 1
  performance: 0.8572
  resilience: 0.8333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - simple-functions
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#radio-group/RadioGroup.mjs:RadioGroup
  - mui/base-ui#tabs/root/TabsRoot.mjs:TabsRoot
  - mui/base-ui#toggle-group/ToggleGroup.mjs:ToggleGroup
  - mui/base-ui#menu/radio-group/MenuRadioGroup.mjs:MenuRadioGroupPlain
  - mui/base-ui#checkbox-group/CheckboxGroup.mjs:CheckboxGroup
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 0d1ead175199
---

# NavigationMenuRoot

[← all components](../../README.md) · 66.6 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title NavigationMenuRoot
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationMenuRoot"]{1.000, 0.714, 0.429, 0.000, 0.857, 0.729, 1.000, 1.000, 0.833, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 71% |
| Documentation | 0.10 | 70% | 3 of 6 | 43%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 73% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 83% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue, value, onValueChange, actionsRef, delay, closeDelay, orientation, onOpenChangeComplete. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: defaultValue, value, onValueChange, actionsRef, delay, closeDelay, orientation, onOpenChangeComplete. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 25% | No function in the component is too complex to follow. | The most complex function scores 25 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 11 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

11 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `navigation-menu/root/NavigationMenuRoot.mjs:233` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:234` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:235` | `no-unused-vars` | error | Variable 'defaultValue' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:236` | `no-unused-vars` | error | Variable 'valueParam' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:237` | `no-unused-vars` | error | Variable 'onValueChange' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:238` | `no-unused-vars` | error | Variable 'actionsRef' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:239` | `no-unused-vars` | error | Variable 'delay' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:240` | `no-unused-vars` | error | Variable 'closeDelay' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:241` | `no-unused-vars` | error | Variable 'orientation' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:242` | `no-unused-vars` | error | Variable 'onOpenChangeComplete' is declared but never used. Unused variables should start with a '_'. |
| `navigation-menu/root/NavigationMenuRoot.mjs:243` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NavigationMenuRootContext.Provider
└─ TreeContext                      text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NavigationMenuRootContext.Provider | `./NavigationMenuRootContext.mjs` | _not audited_ |
| TreeContext | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title NavigationMenuRoot
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NavigationMenuRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroup: [0.82, 0.12]
    TabsRoot: [0.74, 0.41]
    ToggleGroup · base-ui/react: [0.70, 0.29]
    MenuRadioGroupPlain: [0.64, 0.52]
    CheckboxGroup: [0.52, 0.52]
    AccordionRoot: [0.44, 0.51]
    SelectProvider: [0.27, 0.90]
    DropdownProvider: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [RadioGroup](base-ui-react-radiogroup.md) |
| 0.26 | 1 | [TabsRoot](base-ui-react-tabsroot.md) |
| 0.26 | 1 | [ToggleGroup · @base-ui/react](base-ui-react-togglegroup.md) |
| 0.26 | 1 | [MenuRadioGroupPlain](base-ui-react-menuradiogroupplain.md) |
| 0.27 | 1 | [CheckboxGroup](base-ui-react-checkboxgroup.md) |
| 0.27 | 1 | [AccordionRoot](base-ui-react-accordionroot.md) |
| 0.28 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.29 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.30 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.31 | 1 | [CollapsibleRoot](base-ui-react-collapsibleroot.md) |
| 0.31 | 1 | [SliderRoot](base-ui-react-sliderroot.md) |
| 0.32 | 1 | [MenuCheckboxItem](base-ui-react-menucheckboxitem.md) |
| 0.32 | 1 | [InputField](../leboncoin-spark-web/spark-inputfield.md) |
| 0.32 | 1 | [FieldControl](base-ui-react-fieldcontrol.md) |
| 0.33 | 1 | [AccordionItem](base-ui-react-accordionitem.md) |
| 0.35 | 1 | [ResponseGrid](../react-component-table/rc-component-table-responsegrid.md) |
| 0.35 | 1 | [ToggleGroup · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-togglegroup.md) |
| 0.35 | 1 | [DropdownField](../leboncoin-spark-web/spark-dropdownfield.md) |
| 0.36 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.36 | 1 | [Placeholder](../react-component-tour/rc-component-tour-placeholder.md) |
| 0.36 | 1 | [ProgressIndicator](../leboncoin-spark-web/spark-ui-components-progressindicator.md) |
| 0.36 | 1 | [Toggle](base-ui-react-toggle.md) |
| 0.36 | 1 | [Ellipsis](../tusen-ai-naive-ui/naive-ui-ellipsis.md) |
| 0.36 | 1 | [SliderTooltip](../ant-design-ant-design/antd-slidertooltip.md) |
| 0.36 | 1 | [Form](base-ui-react-form.md) |
| 0.37 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.37 | 3 | [Slider.Control](../leboncoin-spark-web/spark-ui-components-slider-control.md), [Slider.Indicator](../leboncoin-spark-web/spark-ui-components-slider-indicator.md), [Slider.Track](../leboncoin-spark-web/spark-ui-components-slider-track.md) |
| 0.37 | 1 | [SelectItem](base-ui-react-selectitem.md) |
| 0.37 | 1 | [CollapseTransition](../tusen-ai-naive-ui/naive-ui-collapsetransition.md) |
| 0.37 | 1 | [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) |
| 0.37 | 1 | [MultipleContent](../react-component-select/rc-component-select-multiplecontent.md) |
| 0.37 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.37 | 1 | [RadioGroupOption](../tailwindlabs-headlessui/headlessui-react-radiogroupoption.md) |
| 0.37 | 1 | [ColorInputUnit](../tusen-ai-naive-ui/naive-ui-colorinputunit.md) |
| 0.37 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `navigation-menu/root/NavigationMenuRoot.mjs`
- Read on 2026-12-02
- Fingerprint `0d1ead175199`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
