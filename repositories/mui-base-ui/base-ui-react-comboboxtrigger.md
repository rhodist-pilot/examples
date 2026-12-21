---
name: ComboboxTrigger
repository: mui/base-ui
source: combobox/trigger/ComboboxTrigger.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.33
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ComboboxTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxTrigger"]{1.0000, 1.0000, 0.8889, 0.4762, 0.8572, 0.6667, 1.0000, 0.3333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 39. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ComboboxTrigger.mjs:32`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxTrigger.mjs:33`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxTrigger.mjs:37`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 53158 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ComboboxTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMenuTrigger: [0.54, 0.44]
    AlertDialogTrigger: [0.51, 0.35]
    DialogTrigger · radix-ui/react-dialog: [0.51, 0.37]
    PopoverTrigger: [0.51, 0.38]
    DialogTrigger · bits-ui: [0.49, 0.24]
    NavigationMenuTrigger: [0.47, 0.32]
    AccordionTrigger: [0.45, 0.49]
    Collapsible.Trigger: [0.45, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 78.9 | Both are buttons. Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can be read-only, be required and react to hover. Only DropdownMenuTrigger can appear only sometimes, and has a button that can be disabled. |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can be read-only, be required and react to hover. |
| [DialogTrigger · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 74.5 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can be read-only, be required and react to hover. |
| [PopoverTrigger](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 74.9 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can be read-only, be required and react to hover. Only PopoverTrigger can appear only sometimes. |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can be read-only, be required and react to hover. Only DialogTrigger · bits-ui can appear only sometimes, has a button that can be disabled, and has room for content in a button. |
| [NavigationMenuTrigger](../rhodist-pilot-bits-ui/bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one has a button that can be read-only, be required and open a popup. Only NavigationMenuTrigger has text that can control another part and show content, and has a button that can be disabled. |
| [AccordionTrigger](base-ui-react-accordiontrigger.md) | @base-ui/react | React | 81.9 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be read-only, be required and open a popup. |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be read-only, be required and open a popup. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
