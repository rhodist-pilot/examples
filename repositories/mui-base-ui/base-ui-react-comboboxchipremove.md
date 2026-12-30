---
name: ComboboxChipRemove
repository: mui/base-ui
source: combobox/chip-remove/ComboboxChipRemove.mjs
framework: React
written or installed: installed
author: MUI Team
score: 87.23
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComboboxChipRemove

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxChipRemove
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxChipRemove"]{1.0000, 1.0000, 0.8800, 0.4571, 0.8572, 1.0000, 1.0000, 0.4000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ComboboxChipRemove.mjs:22`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxChipRemove.mjs:23`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxChipRemove.mjs:26`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title ComboboxChipRemove
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxChipRemove: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogClose: [0.66, 0.16]
    ToolbarButton: [0.66, 0.23]
    ComboboxClear: [0.64, 0.54]
    PopoverClose: [0.62, 0.14]
    ColorClear: [0.60, 0.12]
    AccordionTrigger: [0.56, 0.17]
    PaginationPage: [0.54, 0.23]
    PaginationNextButton: [0.54, 0.17]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only DialogClose can appear only sometimes, has a button that can be disabled, and has room for content in a button. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only ToolbarButton can appear only sometimes, has a button that can be disabled, and has room for content in a button. |
| [ComboboxClear](base-ui-react-comboboxclear.md) | @base-ui/react | React | 89.5 | Both are buttons. Both have a button that can take focus, show content and be pressed. | Only this one has a button that can respond to keys. Only ComboboxClear can appear only sometimes. |
| [PopoverClose](../rhodist-pilot-bits-ui/bits-ui-popoverclose.md) | bits-ui | Svelte | 65.6 | Both are buttons. Both have a button that can respond to keys, show content and be pressed. | Only this one has a button that can take focus. Only PopoverClose can appear only sometimes, and has room for content in a button and room for content. |
| [ColorClear](../rhodist-pilot-ant-design/antd-colorclear.md) | antd | React | 64.2 | Both are buttons. Both have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can show content. Only ColorClear has a button that can carry a label and be disabled. |
| [AccordionTrigger](../rhodist-pilot-bits-ui/bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only AccordionTrigger can appear only sometimes, and has a button that can open and close and be disabled. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 70.8 | Both are buttons. Both have a button that can respond to keys, show content and be pressed. | Only this one has a button that can take focus. Only PaginationPage can appear only sometimes, has a button that can carry a label, and has room for content in a button. |
| [PaginationNextButton](../rhodist-pilot-bits-ui/bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, show content and be pressed. | Only this one has a button that can take focus. Only PaginationNextButton can appear only sometimes, has a button that can be disabled, and has room for content in a button. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
