---
name: SelectTrigger
repository: mui/base-ui
source: select/trigger/SelectTrigger.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.58
findings:
  - component description
  - few runtime dependencies
  - focus management
  - form integration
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

# SelectTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectTrigger"]{0.9333, 1.0000, 0.9048, 0.4082, 0.8572, 0.7792, 1.0000, 0.2857, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, id. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 21. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `SelectTrigger.mjs:41`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectTrigger.mjs:42`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectTrigger.mjs:46`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 38006 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SelectTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectTrigger · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxInput: [0.57, 0.41]
    SelectTrigger · radix-ui/react-select: [0.56, 0.37]
    SelectTrigger · bits-ui: [0.51, 0.22]
    CommandInput: [0.47, 0.30]
    Select.Items: [0.44, 0.41]
    SelectBubbleInput: [0.38, 0.33]
    Dropdown: [0.35, 0.45]
    ComboboxVirtualized: [0.35, 0.06]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both are combo boxes. Both have a combo box that can react to focus, take focus, control another part and carry a label. | Only this one has a combo box that can be read-only, open a popup and be pressed. Only ComboboxInput has a combo box that can track an active item, respond to keys and suggest entries. |
| [SelectTrigger · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 73.9 | Both are combo boxes. Both have a combo box that can be pressed, be required, control another part and show content. | Only this one has a combo box that can be read-only, open a popup and react to focus. Only SelectTrigger · @radix-ui/react-select has a combo box that can respond to keys, suggest entries and be disabled. |
| [SelectTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selecttrigger.md) | bits-ui | Svelte | 64.6 | Both are combo boxes. Both have a combo box that can open a popup, be pressed, control another part and show content. | Only this one has a combo box that can be read-only, be required and react to focus. Only SelectTrigger · bits-ui has a combo box that can track an active item, respond to keys and be disabled. |
| [CommandInput](../rhodist-pilot-bits-ui/bits-ui-commandinput.md) | bits-ui | Svelte | 69.6 | Both are combo boxes. Both have a combo box that can control another part, carry a label, open and close and change a value. | Only this one has a combo box that can be read-only, open a popup and be pressed. Only CommandInput can appear only sometimes, and has a combo box that can track an active item and suggest entries. |
| [Select.Items](../rhodist-pilot-spark-web/spark-ui-components-select-items.md) | @spark-ui/components | React | 76.4 | Both are combo boxes. Both have a combo box that can be required, carry a label, show content and change a value. | Only this one has a combo box that can be read-only, open a popup and be pressed. Only Select.Items has a combo box that can work in a form and be disabled, and has room for content in a combo box. |
| [SelectBubbleInput](../rhodist-pilot-primitives/radix-ui-react-select-selectbubbleinput.md) | @radix-ui/react-select | React | 71.4 | Both are combo boxes. Both have a combo box that can be required, take focus, show content and change a value. | Only this one has a combo box that can be read-only, open a popup and be pressed. Only SelectBubbleInput has a combo box that can be hidden and work in a form, and has an option that can hold a value. Not found in SelectBubbleInput: what it is made of. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both can be pressed, and have a combo box that can open and close, change a value and hold a value. | Only this one has a combo box that can be read-only, open a popup and be required. Only Dropdown has a menu that can open and close and show content, and has a menu in a combo box. |
| [ComboboxVirtualized](../rhodist-pilot-headlessui/playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both are combo boxes. Both have a combo box that can react to focus, take focus, control another part and carry a label. | Only this one has a combo box that can be read-only and be required. Only ComboboxVirtualized has an option that can hold a value, and has a combo box that can track an active item and respond to keys. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
