---
name: ComboboxChipRemove
repository: mui/base-ui
source: combobox/chip-remove/ComboboxChipRemove.mjs
framework: React
written or installed: installed
author: MUI Team
score: 85.69
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ComboboxChipRemove

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxChipRemove
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxChipRemove"]{1.0000, 1.0000, 0.8800, 0.4571, 0.8572, 1.0000, 1.0000, 0.4000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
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
    DialogClose: [0.66, 0.18]
    ToolbarButton: [0.66, 0.26]
    ComboboxClear: [0.64, 0.54]
    PopoverClose: [0.62, 0.17]
    ColorClear: [0.60, 0.14]
    AccordionTrigger: [0.56, 0.19]
    PaginationPage: [0.54, 0.20]
    PaginationNextButton: [0.54, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only DialogClose can appear only sometimes, has a button that can be disabled, and has room for content in a button. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only ToolbarButton can appear only sometimes, has a button that can be disabled, and has room for content in a button. |
| [ComboboxClear](base-ui-react-comboboxclear.md) | @base-ui/react | React | 87.9 | Both are buttons. Both have a button that can take focus, show content and be pressed. | Only this one has a button that can respond to keys. Only ComboboxClear can appear only sometimes. |
| [PopoverClose](../rhodist-pilot-bits-ui/bits-ui-popoverclose.md) | bits-ui | Svelte | 65.6 | Both are buttons. Both have a button that can respond to keys, show content and be pressed. | Only this one has a button that can take focus. Only PopoverClose can appear only sometimes, and has room for content in a button and room for content. |
| [ColorClear](../rhodist-pilot-ant-design/antd-colorclear.md) | antd | React | 64.2 | Both are buttons. Both have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can show content. Only ColorClear has a button that can carry a label and be disabled. |
| [AccordionTrigger](../rhodist-pilot-bits-ui/bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only AccordionTrigger can appear only sometimes, and has a button that can open and close and be disabled. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both are buttons. Both have a button that can respond to keys, show content and be pressed. | Only this one has a button that can take focus. Only PaginationPage can appear only sometimes, has a button that can carry a label, and has room for content in a button. |
| [PaginationNextButton](../rhodist-pilot-bits-ui/bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, show content and be pressed. | Only this one has a button that can take focus. Only PaginationNextButton can appear only sometimes, has a button that can be disabled, and has room for content in a button. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
