---
name: ComboboxTrigger
repository: mui/base-ui
source: combobox/trigger/ComboboxTrigger.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.87
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComboboxTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxTrigger"]{1.0000, 1.0000, 0.8889, 0.4762, 0.8572, 0.6667, 1.0000, 0.3333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 39 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ComboboxTrigger.mjs:32`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxTrigger.mjs:33`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxTrigger.mjs:37`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 53.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ComboboxTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMenuTrigger: [0.54, 0.43]
    AlertDialogTrigger: [0.51, 0.32]
    DialogTrigger · radix-ui/react-dialog: [0.51, 0.37]
    PopoverTrigger: [0.51, 0.37]
    DialogTrigger · bits-ui: [0.49, 0.21]
    NavigationMenuTrigger: [0.47, 0.29]
    AccordionTrigger: [0.45, 0.49]
    Collapsible.Trigger: [0.45, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both are buttons. Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can be read-only, be required and react to hover. Only DropdownMenuTrigger can appear only sometimes, and has a button that can be disabled. |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can be read-only, be required and react to hover. |
| [DialogTrigger · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 75.9 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can be read-only, be required and react to hover. |
| [PopoverTrigger](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 76.2 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can be read-only, be required and react to hover. Only PopoverTrigger can appear only sometimes. |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can be read-only, be required and react to hover. Only DialogTrigger · bits-ui can appear only sometimes, has a button that can be disabled, and has room for content in a button. |
| [NavigationMenuTrigger](../rhodist-pilot-bits-ui/bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one has a button that can be read-only, be required and open a popup. Only NavigationMenuTrigger has text that can control another part and show content, and has a button that can be disabled. |
| [AccordionTrigger](base-ui-react-accordiontrigger.md) | @base-ui/react | React | 83.5 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be read-only, be required and open a popup. |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be read-only, be required and open a popup. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
