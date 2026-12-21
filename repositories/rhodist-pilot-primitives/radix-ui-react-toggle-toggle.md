---
name: Toggle
repository: rhodist-pilot/primitives
source: packages/react/toggle/src/toggle.tsx
framework: React
written or installed: written
owner: none
score: 85.44
findings:
  - component description
  - composed content
  - edge case coverage
  - input defaults
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Toggle · @base-ui/react
  - ToggleGroup.Toggle
  - VueSwitch
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Toggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Toggle"]{1.0000, 1.0000, 0.8571, 0.3571, 0.7692, 1.0000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.button"] --> c["Toggle"]
  c --> u0["ToggleGroupItem"]
```

**Components built on Toggle**

- [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md)

## Similarity

```mermaid
quadrantChart
    title Toggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toggle · radix-ui/react-toggle: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle · base-ui/react: [0.82, 0.45]
    ToggleGroup.Toggle: [0.82, 0.44]
    VueSwitch: [0.81, 0.40]
    Toggle · bits-ui: [0.65, 0.29]
    AlertDialog.Action: [0.52, 0.42]
    AlertDialog.Cancel: [0.52, 0.42]
    AlertDialogAction: [0.52, 0.30]
    AlertDialogCancel: [0.52, 0.30]
```

The most similar is Toggle · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toggle · @base-ui/react](../mui-base-ui/base-ui-react-toggle.md) | @base-ui/react | React | 82.7 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only Toggle · @base-ui/react can appear only sometimes. |
| [ToggleGroup.Toggle](../rhodist-pilot-spark-web/spark-ui-components-togglegroup-toggle.md) | @spark-ui/components | React | 82.0 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only ToggleGroup.Toggle can appear only sometimes. |
| [VueSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-vueswitch.md) | @fixture/feature-stated-role | Vue | 79.2 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only VueSwitch has room for content in a button. |
| [Toggle · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toggle.md) | bits-ui | Svelte | 72.7 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only Toggle · bits-ui can appear only sometimes, has a button that can be disabled, and has room for content in a button. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one has a button that can stay pressed. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one has a button that can stay pressed. |
| [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one has a button that can stay pressed. |
| [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one has a button that can stay pressed. |
