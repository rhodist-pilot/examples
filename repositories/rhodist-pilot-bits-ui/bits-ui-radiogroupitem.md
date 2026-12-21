---
name: RadioGroupItem
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/radio-group/components/radio-group-item.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 70.06
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RadioGroupItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroupItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RadioGroupItem"]{1.0000, 1.0000, 0.7333, 0.1667, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, children, child, ref. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title RadioGroupItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroupItem: [0.93, 0.50] radius: 8, color: #1a7f37
    WaRadio: [0.67, 0.63]
    RadioGroupOption: [0.63, 0.65]
    SegmentedControl.Item: [0.58, 0.68]
    RatingStar: [0.57, 0.61]
    RadioTrigger: [0.54, 0.47]
    RadioRoot: [0.54, 0.64]
    RadioButton: [0.49, 0.82]
    SparkRadioButton: [0.49, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one has a radio button that can respond to keys and react to focus, and has room for content. Only WaRadio has an icon that can draw a picture, and has text in a radio button and an icon in text. |
| [RadioGroupOption](../rhodist-pilot-headlessui/headlessui-vue-radiogroupoption.md) | @headlessui/vue | Vue | 79.1 | Both are radio buttons. Both have a radio button that can react to focus, show content, take focus and be pressed. | Only this one can appear only sometimes, has a radio button that can respond to keys, and has room for content in a radio button. Only RadioGroupOption has a radio button that can carry a description and carry a label. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one has a radio button that can respond to keys and react to focus, and has room for content. Only SegmentedControl.Item can work in a form and hold a value, and has text that can show content. |
| [RatingStar](../rhodist-pilot-spark-web/spark-ui-components-ratingstar.md) | @spark-ui/components | React | 76.8 | Both are radio buttons. Both have a radio button that can respond to keys, show content, take focus and be pressed. | Only this one has a radio button that can react to focus and be disabled, and has room for content. Only RatingStar has a radio button that can react to hover and carry a label, and has text that can show content. |
| [RadioTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can show content, be pressed, be disabled and change a value. | Only this one has a radio button that can respond to keys, react to focus and take focus. Only RadioTrigger has a radio button that can hold a value. |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | @base-ui/react | React | 78.7 | Both are radio buttons. Both have a radio button that can respond to keys, react to focus, show content and take focus. | Only this one has room for content in a radio button and room for content. Only RadioRoot has a radio button that can be read-only, be hidden and be required. |
| [RadioButton](../rhodist-pilot-spark-android/spark-radiobutton.md) | spark | Jetpack Compose | 89.3 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can respond to keys, react to focus and show content. Only RadioButton has a radio button that can be selected. |
| [SparkRadioButton](../rhodist-pilot-spark-android/spark-sparkradiobutton.md) | spark | Jetpack Compose | 80.3 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can respond to keys, react to focus and show content. Only SparkRadioButton has a radio button that can be selected. |
