---
name: ToolbarInput
repository: mui/base-ui
source: toolbar/input/ToolbarInput.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.19
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ToolbarInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToolbarInput"]{1.0000, 1.0000, 0.8333, 0.4762, 0.8572, 0.9167, 1.0000, 0.3333, 0.6000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CompositeItem"] --> c["ToolbarInput"]
```

## Similarity

```mermaid
quadrantChart
    title ToolbarInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToolbarInput: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipInput: [0.28, 0.09]
    Component: [0.28, 0.25]
    Field: [0.28, 0.33]
    FieldControl: [0.28, 0.51]
    FormControl: [0.28, 0.37]
    Input · base-ui/react: [0.28, 0.44]
    Input · playground-react: [0.28, 0.08]
    Input · spark-ui/components: [0.28, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChipInput](../rhodist-pilot-spark-android/spark-catalog-chipinput.md) | spark-catalog | Jetpack Compose | 58.3 | Both are text fields. Both have a text field. | Only ChipInput has a text field that can submit a form, ask for a kind of keyboard and change a value. |
| [Component](../ankurk91-vue-flatpickr-component/vue-flatpickr-component-component.md) | vue-flatpickr-component | Vue | 67.9 | Both are text fields. Both have a text field. | Only Component has a text field that can be disabled, change a value and hold a value. |
| [Field](../rhodist-pilot-known-components/acme-field-views-field.md) | acme-field-views | Android Views | 72.7 | Both are text fields. Both have a text field. | Only Field has a text field that can carry a label, ask for a kind of keyboard and set how many lines it shows. |
| [FieldControl](base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field. | Only FieldControl has a text field that can carry a label, work in a form and take focus when shown. |
| [FormControl](../rhodist-pilot-primitives/radix-ui-react-form-formcontrol.md) | @radix-ui/react-form | React | 75.4 | Both are text fields. Both have a text field. | Only FormControl has a text field that can carry a label, work in a form and carry a description. |
| [Input · @base-ui/react](base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field. | Only Input · @base-ui/react has a text field that can carry a label, work in a form and take focus when shown. |
| [Input · playground-react](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field. | Only Input · playground-react has a text field that can change a value and hold a value. |
| [Input · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field. | Only Input · @spark-ui/components has a text field that can work in a form, be required and carry a description. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
