---
component: mui/base-ui#radio/root/RadioRoot.mjs:RadioRoot
name: RadioRoot
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 63.57
dimensions:
  accessibility: 1
  api-design: 0.5571
  code-quality: 0.6667
  composition: 0.6
  dependencies: 1
  documentation: 0.2143
  i18n: 0
  performance: 0.8572
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - form-integration
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#select/item/SelectItem.mjs:SelectItem
  - react-component/tour#es/Placeholder.js:Placeholder
  - mui/base-ui#meter/root/MeterRoot.mjs:MeterRoot
  - mui/base-ui#progress/root/ProgressRoot.mjs:ProgressRoot
  - ant-design/x#es/bubble/System.js:ForwardSystemBubble
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 2a337ec38179
---

# RadioRoot

[← all components](../../README.md) · 63.6 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title RadioRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["RadioRoot"]{1.000, 1.000, 0.557, 0.214, 0.000, 0.857, 0.667, 1.000, 0.000, 0.667, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 56%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, disabled, readOnly, required, aria-labelledby, value, inputRef, nativeButton, id, style. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'className', 'aria-labelledby', 'value', 'inputRef', 'id', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 34 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, className, disabled, readOnly, required, aria-labelledby, value, inputRef, nativeButton, id, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RadioRootContext.Provider  text from computed
├─ CompositeItem           when isRadioGroup is true
└─ input
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) | `../../internals/composite/item/CompositeItem.mjs` | 56.7 |
| RadioRootContext.Provider | `./RadioRootContext.mjs` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title RadioRoot
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RadioRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectItem: [0.82, 0.56]
    Placeholder: [0.77, 0.32]
    MeterRoot +1 tied: [0.21, 0.90]
    ForwardSystemBubble: [0.19, 0.43]
    NavigationMenuItem: [0.14, 0.41]
    ComboboxPositioner: [0.09, 0.37]
    ForwardDividerBubble: [0.09, 0.43]
    PopoverPositioner: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [SelectItem](base-ui-react-selectitem.md) |
| 0.23 | 1 | [Placeholder](../react-component-tour/rc-component-tour-placeholder.md) |
| 0.25 | 2 | [MeterRoot](base-ui-react-meterroot.md), [ProgressRoot](base-ui-react-progressroot.md) |
| 0.25 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.25 | 1 | [NavigationMenuItem](base-ui-react-navigationmenuitem.md) |
| 0.26 | 1 | [ComboboxPositioner](base-ui-react-comboboxpositioner.md) |
| 0.26 | 1 | [ForwardDividerBubble](../ant-design-x/ant-design-x-forwarddividerbubble.md) |
| 0.26 | 1 | [PopoverPositioner](base-ui-react-popoverpositioner.md) |
| 0.26 | 1 | [SelectPositioner](base-ui-react-selectpositioner.md) |
| 0.26 | 1 | [Menubar](base-ui-react-menubar.md) |
| 0.26 | 1 | [ToolbarRoot](base-ui-react-toolbarroot.md) |
| 0.26 | 1 | [Toggle](base-ui-react-toggle.md) |
| 0.26 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.26 | 1 | [MenuPositioner](base-ui-react-menupositioner.md) |
| 0.27 | 1 | [PreviewCardPositioner](base-ui-react-previewcardpositioner.md) |
| 0.27 | 1 | [ToolbarButton](base-ui-react-toolbarbutton.md) |
| 0.27 | 1 | [NavigationMenuPositioner](base-ui-react-navigationmenupositioner.md) |
| 0.27 | 1 | [TooltipPositioner](base-ui-react-tooltippositioner.md) |
| 0.27 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.27 | 1 | [TabsList](base-ui-react-tabslist.md) |
| 0.27 | 1 | [ScrollAreaScrollbar](base-ui-react-scrollareascrollbar.md) |
| 0.27 | 2 | [NavigationMenuLink](base-ui-react-navigationmenulink.md), [ToolbarInput](base-ui-react-toolbarinput.md) |
| 0.27 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.28 | 1 | [FieldItem](base-ui-react-fielditem.md) |
| 0.28 | 1 | [SwitchRoot](base-ui-react-switchroot.md) |
| 0.28 | 2 | [FieldsetRoot](base-ui-react-fieldsetroot.md), [ToolbarGroup](base-ui-react-toolbargroup.md) |
| 0.28 | 1 | [ScrollAreaRoot](base-ui-react-scrollarearoot.md) |
| 0.28 | 1 | [ComboboxGroup](base-ui-react-comboboxgroup.md) |
| 0.28 | 3 | [Slider.Control](../leboncoin-spark-web/spark-ui-components-slider-control.md), [Slider.Indicator](../leboncoin-spark-web/spark-ui-components-slider-indicator.md), [Slider.Track](../leboncoin-spark-web/spark-ui-components-slider-track.md) |
| 0.29 | 1 | [CheckboxRoot](base-ui-react-checkboxroot.md) |
| 0.29 | 1 | [ComboboxChips](base-ui-react-comboboxchips.md) |
| 0.29 | 1 | [ComboboxPopup](base-ui-react-comboboxpopup.md) |
| 0.29 | 1 | [NavigationMenuList](base-ui-react-navigationmenulist.md) |
| 0.29 | 1 | [AvatarRoot](base-ui-react-avatarroot.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `radio/root/RadioRoot.mjs`
- Read on 2026-12-02
- Fingerprint `2a337ec38179`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
