---
name: RadioGroup
repository: rhodist-pilot/primitives
source: packages/react/radio-group/src/radio-group.tsx
framework: React
written or installed: written
owner: none
score: 81.76
findings:
  - component description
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
rhodist version: source-253f0ffe9790
---

# RadioGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioGroup"]{1.0000, 1.0000, 0.8857, 0.0714, 0.8615, 0.5715, 1.0000, 1.0000, 0.4545, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: name, form, required, disabled, dir, orientation, loop, defaultValue, value, onValueChange, \_\_scopeRadioGroup. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 9 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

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
    RadioGroup · bits-ui: [0.40, 0.37]
    TypedSegmented: [0.37, 0.42]
    SegmentedControl: [0.35, 0.59]
    WaRadioGroup: [0.35, 0.38]
    RadioGroup · headlessui/vue: [0.32, 0.51]
    Rating: [0.27, 0.41]
    NzSegmented: [0.26, 0.39]
    ToggleGroup: [0.24, 0.40]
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
