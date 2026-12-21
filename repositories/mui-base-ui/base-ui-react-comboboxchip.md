---
name: ComboboxChip
repository: mui/base-ui
source: combobox/chip/ComboboxChip.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.52
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ComboboxChip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxChip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxChip"]{1.0000, 1.0000, 0.8000, 0.5714, 0.8572, 0.7917, 1.0000, 0.0000, 0.7500, 1.0000}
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

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ComboboxChip.mjs:25`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxChip.mjs:26`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxChip.mjs:27`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 20871 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ComboboxChipContext.Provider"] --> c["ComboboxChip"]
```

## Similarity

```mermaid
quadrantChart
    title ComboboxChip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxChip: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarGrid: [0.25, 0.22]
    DialogClose: [0.19, 0.25]
    ToolbarButton: [0.19, 0.33]
    ComboboxList: [0.17, 0.40]
    ColorClear: [0.16, 0.21]
    ColorPicker: [0.15, 0.50]
    ColorTrigger: [0.15, 0.19]
    SelectDemoCustomValue: [0.15, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarGrid](../rhodist-pilot-bits-ui/bits-ui-calendargrid.md) | bits-ui | Svelte | 64.5 | Both can be read-only, be disabled, take focus and show content. | Only this one can respond to keys. Only CalendarGrid can appear only sometimes, and has room for content in a grid. Not found in this one: what it is for. |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, be disabled, take focus and show content. | Only this one can be read-only. Only DialogClose can appear only sometimes, has a button that can be pressed, and has room for content in a button. Not found in this one: what it is for. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both can respond to keys, be disabled, take focus and show content. | Only this one can be read-only. Only ToolbarButton can appear only sometimes, has a button that can be pressed, and has room for content in a button. Not found in this one: what it is for. |
| [ComboboxList](base-ui-react-comboboxlist.md) | @base-ui/react | React | 75.3 | Both can be read-only, respond to keys, take focus and show content. | Only this one can be disabled. Only ComboboxList can take several choices and appear only sometimes. Not found in either: what it is for. |
| [ColorClear](../rhodist-pilot-ant-design/antd-colorclear.md) | antd | React | 64.2 | Both can respond to keys, be disabled and take focus. | Only this one can be read-only and show content. Only ColorClear has a button that can carry a label and be pressed. Not found in this one: what it is for. |
| [ColorPicker](../rhodist-pilot-ant-design/antd-colorpicker.md) | antd | React | 81.6 | Both can respond to keys, be disabled, take focus and show content. | Only this one can be read-only. Only ColorPicker can appear only sometimes, and has a button that can carry a label and be pressed. Not found in either: what it is for. |
| [ColorTrigger](../rhodist-pilot-ant-design/antd-colortrigger.md) | antd | React | 63.1 | Both can respond to keys, be disabled, take focus and show content. | Only this one can be read-only. Only ColorTrigger can appear only sometimes, and has a button that can carry a label and be pressed. Not found in either: what it is for. |
| [SelectDemoCustomValue](../rhodist-pilot-bits-ui/docs-selectdemocustomvalue.md) | docs | Svelte | 59.5 | Both can respond to keys, be disabled, take focus and show content. | Only this one can be read-only. Only SelectDemoCustomValue can appear only sometimes, and has a button that can carry a label and be pressed. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
