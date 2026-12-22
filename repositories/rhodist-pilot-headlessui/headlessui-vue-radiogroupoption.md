---
name: RadioGroupOption
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/radio-group/radio-group.ts
framework: Vue
written or installed: written
owner: none
score: 79.06
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few todos
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# RadioGroupOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroupOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioGroupOption"]{0.8636, 1.0000, 0.7917, 0.0714, 0.8308, 1.0000, 0.7772, 1.0000, 0.7500, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, value, disabled, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 26. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 322 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["RadioGroupOption"] --> u0["Form"]
  c --> u1["RadioGroup"]
```

**Components built on RadioGroupOption**

- [Form](playground-vue-form.md)
- [RadioGroup](playground-vue-radiogroup.md)

## Similarity

```mermaid
quadrantChart
    title RadioGroupOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroupOption: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroupItem: [0.63, 0.35]
    WaRadio: [0.58, 0.48]
    RadioTrigger: [0.57, 0.32]
    RadioRoot: [0.54, 0.49]
    SegmentedControl.Item: [0.54, 0.53]
    RadioButton: [0.52, 0.67]
    SparkRadioButton: [0.52, 0.52]
    Standalone: [0.52, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioGroupItem](../rhodist-pilot-bits-ui/bits-ui-radiogroupitem.md) | bits-ui | Svelte | 70.1 | Both are radio buttons. Both have a radio button that can react to focus, show content, take focus and be pressed. | Only this one has a radio button that can carry a description and carry a label. Only RadioGroupItem can appear only sometimes, has a radio button that can respond to keys, and has room for content in a radio button. |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one has a radio button that can carry a description, carry a label and react to focus. Only WaRadio can appear only sometimes, and has room for content in a radio button and text in a radio button. |
| [RadioTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can show content, be pressed, be disabled and change a value. | Only this one has a radio button that can carry a description, carry a label and react to focus. Only RadioTrigger has a radio button that can hold a value. |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | @base-ui/react | React | 78.7 | Both are radio buttons. Both have a radio button that can carry a label, react to focus, show content and take focus. | Only this one has a radio button that can carry a description. Only RadioRoot has a radio button that can be read-only, be hidden and be required. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one has a radio button that can carry a description, carry a label and react to focus. Only SegmentedControl.Item can work in a form and hold a value, and has text that can show content. |
| [RadioButton](../rhodist-pilot-spark-android/spark-radiobutton.md) | spark | Jetpack Compose | 89.3 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can carry a description, carry a label and react to focus. Only RadioButton has a radio button that can be selected. |
| [SparkRadioButton](../rhodist-pilot-spark-android/spark-sparkradiobutton.md) | spark | Jetpack Compose | 80.3 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can carry a description, carry a label and react to focus. Only SparkRadioButton has a radio button that can be selected. |
| [Standalone](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) | spark | Jetpack Compose | 89.0 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can carry a description, carry a label and react to focus. Only Standalone has a radio button that can be selected. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
