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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SelectTrigger.mjs:41`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectTrigger.mjs:42`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectTrigger.mjs:46`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 38.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SelectTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectTrigger · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxInput: [0.57, 0.41]
    SelectTrigger · radix-ui/react-select: [0.56, 0.39]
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
| [SelectTrigger · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 75.0 | Both are combo boxes. Both have a combo box that can be pressed, be required, control another part and show content. | Only this one has a combo box that can be read-only, open a popup and react to focus. Only SelectTrigger · @radix-ui/react-select has a combo box that can respond to keys, suggest entries and be disabled. |
| [SelectTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selecttrigger.md) | bits-ui | Svelte | 64.6 | Both are combo boxes. Both have a combo box that can open a popup, be pressed, control another part and show content. | Only this one has a combo box that can be read-only, be required and react to focus. Only SelectTrigger · bits-ui has a combo box that can track an active item, respond to keys and be disabled. |
| [CommandInput](../rhodist-pilot-bits-ui/bits-ui-commandinput.md) | bits-ui | Svelte | 69.6 | Both are combo boxes. Both have a combo box that can control another part, carry a label, open and close and change a value. | Only this one has a combo box that can be read-only, open a popup and be pressed. Only CommandInput can appear only sometimes, and has a combo box that can track an active item and suggest entries. |
| [Select.Items](../rhodist-pilot-spark-web/spark-ui-components-select-items.md) | @spark-ui/components | React | 76.4 | Both are combo boxes. Both have a combo box that can be required, carry a label, show content and change a value. | Only this one has a combo box that can be read-only, open a popup and be pressed. Only Select.Items has a combo box that can work in a form and be disabled, and has room for content in a combo box. |
| [SelectBubbleInput](../rhodist-pilot-primitives/radix-ui-react-select-selectbubbleinput.md) | @radix-ui/react-select | React | 71.4 | Both are combo boxes. Both have a combo box that can be required, take focus, show content and change a value. | Only this one has a combo box that can be read-only, open a popup and be pressed. Only SelectBubbleInput has a combo box that can be hidden and work in a form, and has an option that can hold a value. Not found in SelectBubbleInput: what it is made of. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both can be pressed, and have a combo box that can open and close, change a value and hold a value. | Only this one has a combo box that can be read-only, open a popup and be required. Only Dropdown has a menu that can open and close and show content, and has a menu in a combo box. |
| [ComboboxVirtualized](../rhodist-pilot-headlessui/playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both are combo boxes. Both have a combo box that can react to focus, take focus, control another part and carry a label. | Only this one has a combo box that can be read-only and be required. Only ComboboxVirtualized has an option that can hold a value, and has a combo box that can track an active item and respond to keys. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
