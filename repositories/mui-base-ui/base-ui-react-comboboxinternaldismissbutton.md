---
name: ComboboxInternalDismissButton
repository: mui/base-ui
source: combobox/utils/ComboboxInternalDismissButton.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.84
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - style overrides
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComboboxInternalDismissButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxInternalDismissButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["ComboboxInternalDismissButton"]{1.0000, 1.0000, 1.0000, 0.0000, 0.8572, 0.9167, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 18.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["ComboboxInternalDismissButton"] --> u0["ComboboxInput"]
  c --> u1["ComboboxPopup"]
```

**Components built on ComboboxInternalDismissButton**

- [ComboboxInput](base-ui-react-comboboxinput.md)
- [ComboboxPopup](base-ui-react-comboboxpopup.md)

## Similarity

```mermaid
quadrantChart
    title ComboboxInternalDismissButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxInternalDismissButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxPopup: [0.53, 0.31]
    FieldLabel: [0.50, 0.50]
    FormLabel: [0.50, 0.34]
    Label: [0.50, 0.42]
    FocusGuard: [0.48, 0.40]
    FormItemLabel: [0.46, 0.35]
    PriceTag: [0.46, 0.34]
    ScrollNumber: [0.46, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxPopup](base-ui-react-comboboxpopup.md) | @base-ui/react | React | 70.2 | Both have text that can take focus, carry a label, be pressed and show content. | Only ComboboxPopup can react to focus and appear only sometimes. Not found in ComboboxPopup: what it is for. |
| [FieldLabel](base-ui-react-fieldlabel.md) | @base-ui/react | React | 81.8 | Both are text. Both have text that can be pressed and show content. | Only this one has text that can take focus and carry a label. |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both are text. Both have text that can be pressed and show content. | Only this one has text that can take focus and carry a label. |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 76.9 | Both are text. Both have text that can be pressed and show content. | Only this one has text that can take focus and carry a label. |
| [FocusGuard](base-ui-react-focusguard.md) | @base-ui/react | React | 76.0 | Both are text. Both have text that can take focus and show content. | Only this one has text that can carry a label and be pressed. Only FocusGuard has text that can be hidden. |
| [FormItemLabel](../rhodist-pilot-ant-design/antd-formitemlabel.md) | antd | React | 73.0 | Both have text that can take focus, carry a label and show content. | Only this one has text that can be pressed. Only FormItemLabel can appear only sometimes, and has room for content in text. Not found in FormItemLabel: what it is for. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both are text. Both have text that can carry a label and show content. | Only this one has text that can take focus and be pressed. Only PriceTag can appear only sometimes. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both are text. Both have text that can carry a label and show content. | Only this one has text that can take focus and be pressed. Only ScrollNumber can appear only sometimes. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
