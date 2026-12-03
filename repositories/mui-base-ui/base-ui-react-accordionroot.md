---
component: mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
name: AccordionRoot
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 66.81
dimensions:
  accessibility: null
  api-design: 0.6857
  code-quality: 0.9042
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.8572
  resilience: 0.7037
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#toggle-group/ToggleGroup.mjs:ToggleGroup
  - mui/base-ui#checkbox-group/CheckboxGroup.mjs:CheckboxGroup
  - mui/base-ui#menu/radio-group/MenuRadioGroup.mjs:MenuRadioGroupPlain
  - mui/base-ui#tabs/root/TabsRoot.mjs:TabsRoot
  - mui/base-ui#radio-group/RadioGroup.mjs:RadioGroup
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 65d4fb53f6e8
---

# AccordionRoot

[← all components](../../README.md) · 66.8 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title AccordionRoot
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AccordionRoot"]{1.000, 0.686, 0.214, 0.000, 0.857, 0.904, 1.000, 1.000, 0.704, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 69%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 5 of 6 | 90% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 70% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, disabled, hiddenUntilFound, keepMounted, loopFocus, onValueChange, multiple, orientation, value, defaultValue, style. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, className, disabled, hiddenUntilFound, keepMounted, loopFocus, onValueChange, multiple, orientation, value, defaultValue, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 11% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'className', 'hiddenUntilFound', 'keepMounted', 'loopFocus', 'value', 'defaultValue', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 40% | Fix the 4 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

4 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `accordion/root/AccordionRoot.mjs:24` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `accordion/root/AccordionRoot.mjs:25` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `accordion/root/AccordionRoot.mjs:29` | `no-unused-vars` | error | Variable 'loopFocus' is declared but never used. Unused variables should start with a '_'. |
| `accordion/root/AccordionRoot.mjs:35` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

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
AccordionRootContext.Provider
└─ CompositeList               text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AccordionRootContext.Provider | `./AccordionRootContext.mjs` | _not audited_ |
| CompositeList | `../../internals/composite/list/CompositeList.mjs` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title AccordionRoot
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AccordionRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    ToggleGroup: [0.82, 0.27]
    CheckboxGroup: [0.76, 0.51]
    MenuRadioGroupPlain: [0.71, 0.51]
    TabsRoot: [0.60, 0.39]
    RadioGroup: [0.39, 0.10]
    SliderRoot: [0.15, 0.36]
    FieldControl: [0.14, 0.48]
    CollapsibleRoot: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 1 | [ToggleGroup](base-ui-react-togglegroup.md) |
| 0.07 | 1 | [CheckboxGroup](base-ui-react-checkboxgroup.md) |
| 0.08 | 1 | [MenuRadioGroupPlain](base-ui-react-menuradiogroupplain.md) |
| 0.10 | 1 | [TabsRoot](base-ui-react-tabsroot.md) |
| 0.14 | 1 | [RadioGroup](base-ui-react-radiogroup.md) |
| 0.18 | 1 | [SliderRoot](base-ui-react-sliderroot.md) |
| 0.18 | 1 | [FieldControl](base-ui-react-fieldcontrol.md) |
| 0.20 | 1 | [CollapsibleRoot](base-ui-react-collapsibleroot.md) |
| 0.23 | 1 | [AccordionItem](base-ui-react-accordionitem.md) |
| 0.24 | 1 | [Toggle](base-ui-react-toggle.md) |
| 0.25 | 1 | [SelectItem](base-ui-react-selectitem.md) |
| 0.26 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.26 | 2 | [MeterRoot](base-ui-react-meterroot.md), [ProgressRoot](base-ui-react-progressroot.md) |
| 0.27 | 1 | [ComboboxPositioner](base-ui-react-comboboxpositioner.md) |
| 0.27 | 1 | [PopoverPositioner](base-ui-react-popoverpositioner.md) |
| 0.27 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.27 | 1 | [SelectPositioner](base-ui-react-selectpositioner.md) |
| 0.27 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.27 | 1 | [NavigationMenuRoot](base-ui-react-navigationmenuroot.md) |
| 0.27 | 1 | [NavigationMenuItem](base-ui-react-navigationmenuitem.md) |
| 0.27 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.27 | 1 | [ForwardDividerBubble](../ant-design-x/ant-design-x-forwarddividerbubble.md) |
| 0.28 | 1 | [Menubar](base-ui-react-menubar.md) |
| 0.28 | 1 | [ToolbarRoot](base-ui-react-toolbarroot.md) |
| 0.28 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.28 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.28 | 1 | [MenuPositioner](base-ui-react-menupositioner.md) |
| 0.28 | 1 | [ToolbarButton](base-ui-react-toolbarbutton.md) |
| 0.28 | 1 | [NavigationMenuPositioner](base-ui-react-navigationmenupositioner.md) |
| 0.28 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.29 | 1 | [PreviewCardPositioner](base-ui-react-previewcardpositioner.md) |
| 0.29 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.29 | 1 | [TooltipPositioner](base-ui-react-tooltippositioner.md) |
| 0.29 | 1 | [ScrollAreaScrollbar](base-ui-react-scrollareascrollbar.md) |
| 0.29 | 1 | [TabsList](base-ui-react-tabslist.md) |
| 0.29 | 2 | [NavigationMenuLink](base-ui-react-navigationmenulink.md), [ToolbarInput](base-ui-react-toolbarinput.md) |
| 0.29 | 1 | [MenuCheckboxItem](base-ui-react-menucheckboxitem.md) |
| 0.30 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `accordion/root/AccordionRoot.mjs`
- Read on 2026-12-02
- Fingerprint `65d4fb53f6e8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
