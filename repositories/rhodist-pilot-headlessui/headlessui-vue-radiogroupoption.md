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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, value, disabled, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 26 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 322 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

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
