---
name: RadioGroup
repository: rhodist-pilot/primitives
source: packages/react/radio-group/src/radio-group.tsx
framework: React
written or installed: written
owner: none
score: 80.42
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.5.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RadioGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioGroup"]{1.0000, 1.0000, 0.8857, 0.0714, 0.8615, 0.5715, 1.0000, 1.0000, 0.4545, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: name, form, required, disabled, dir, orientation, loop, defaultValue, value, onValueChange, \_\_scopeRadioGroup. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 9 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["RadioGroup"]
  p1["RovingFocusGroup.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RadioGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroup · radix-ui/react-radio-group: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroup · bits-ui: [0.40, 0.39]
    TypedSegmented: [0.37, 0.44]
    SegmentedControl: [0.35, 0.61]
    WaRadioGroup: [0.35, 0.40]
    RadioGroup · headlessui/vue: [0.32, 0.53]
    Rating: [0.27, 0.44]
    NzSegmented: [0.26, 0.41]
    ToggleGroup: [0.24, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioGroup · bits-ui](../rhodist-pilot-bits-ui/bits-ui-radiogroup.md) | bits-ui | Svelte | 73.8 | Both are radio groups. Both can take focus, and have a radio group that can be disabled, be required and show content. | Only this one can react to focus and be pressed, and has a radio group that can run in a set direction. Only RadioGroup · bits-ui has a radio group that can be read-only, has a text field that can be hidden, and has a checkbox that can be hidden. |
| [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) | @rc-component/segmented | React | 76.9 | Both are radio groups. Both can react to focus, be disabled and take focus, and have a radio group that can run in a set direction. | Only this one has a radio group that can be disabled and be required. Only TypedSegmented has a radio button that can respond to keys and work in a form, and has a radio group that can carry a label. |
| [SegmentedControl](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol.md) | @spark-ui/components | React | 87.0 | Both are radio groups. Both have a radio group that can be required and show content. | Only this one can react to focus, and has a radio group that can be disabled and run in a set direction. Only SegmentedControl has a radio group that can be marked invalid, respond to keys and carry a description. |
| [WaRadioGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-waradiogroup.md) | @awesome.me/webawesome | Lit | 74.4 | Both are radio groups. Both can be pressed, and have a radio group that can run in a set direction and show content. | Only this one can react to focus, and has a radio group that can be disabled and be required. Only WaRadioGroup has a radio group that can respond to keys, carry a description and carry a label. |
| [RadioGroup · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-radiogroup.md) | @headlessui/vue | Vue | 82.3 | Both are radio groups. Both have a radio group that can show content. | Only this one has a radio group that can be disabled, run in a set direction and be required. Only RadioGroup · @headlessui/vue has a radio group that can respond to keys, carry a description and carry a label. |
| [Rating](../rhodist-pilot-spark-web/spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both are radio groups. Both can take focus and be pressed, and have a radio group that can be required. | Only this one has a radio group that can be disabled, run in a set direction and show content. Only Rating has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. |
| [NzSegmented](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsegmented.md) | ng-zorro-antd | Angular | 75.1 | Both are radio groups. Both can take focus and show content, and have a radio group. | Only this one has a radio group that can be disabled, run in a set direction and be required. Only NzSegmented can appear only sometimes, has a radio group that can carry a label, and has room for content in a radio group. |
| [ToggleGroup](radix-ui-react-toggle-group-togglegroup.md) | @radix-ui/react-toggle-group | React | 76.0 | Both can react to focus, take focus and be pressed, and have a radio group that can show content. | This one is a radio group and ToggleGroup is a toolbar. Only this one has a radio group that can be disabled, run in a set direction and be required. Only ToggleGroup can appear only sometimes. |
