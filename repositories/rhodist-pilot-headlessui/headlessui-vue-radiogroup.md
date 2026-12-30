---
name: RadioGroup
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/radio-group/radio-group.ts
framework: Vue
written or installed: written
owner: none
score: 82.32
findings:
  - component description
  - edge case coverage
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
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
  curve c["RadioGroup"]{1.0000, 1.0000, 0.9643, 0.0714, 0.8308, 1.0000, 0.7772, 1.0000, 0.7778, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, disabled, by, modelValue, defaultValue, form, name, id, onUpdate:modelValue. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 26 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 322 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["RadioGroup · @headlessui/vue"] --> u0["Form"]
  c --> u1["RadioGroup · playground-vue"]
```

**Components built on RadioGroup**

- [Form](playground-vue-form.md)
- [RadioGroup · playground-vue](playground-vue-radiogroup.md)

## Similarity

```mermaid
quadrantChart
    title RadioGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroup · headlessui/vue: [0.93, 0.50] radius: 8, color: #1a7f37
    SegmentedControl: [0.61, 0.58]
    WaRadioGroup: [0.52, 0.37]
    NzSegmented: [0.35, 0.38]
    RadioGroup · radix-ui/react-radio-group: [0.32, 0.49]
    Rating: [0.29, 0.40]
    DialogPopup: [0.28, 0.42]
    DrawerPopup: [0.28, 0.37]
    TypedSegmented: [0.28, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SegmentedControl](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol.md) | @spark-ui/components | React | 87.0 | Both are radio groups. Both have a radio group that can respond to keys, carry a description, show content and carry a label. | Only SegmentedControl has a radio group that can be marked invalid and be required, and has room for content in a radio group. |
| [WaRadioGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-waradiogroup.md) | @awesome.me/webawesome | Lit | 74.4 | Both are radio groups. Both have a radio group that can respond to keys, carry a description, show content and carry a label. | Only WaRadioGroup has a radio group that can be pressed and run in a set direction, and has text that can be pressed. |
| [NzSegmented](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsegmented.md) | ng-zorro-antd | Angular | 75.1 | Both are radio groups. Both can show content, and have a radio group that can carry a label. | Only this one has a radio group that can respond to keys, carry a description and show content. Only NzSegmented has a radio group that can take focus, has text that can show content, and has room for content in a radio group. |
| [RadioGroup · @radix-ui/react-radio-group](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroup.md) | @radix-ui/react-radio-group | React | 81.8 | Both are radio groups. Both have a radio group that can show content. | Only this one has a radio group that can respond to keys, carry a description and carry a label. Only RadioGroup · @radix-ui/react-radio-group has a radio group that can be disabled, run in a set direction and be required. |
| [Rating](../rhodist-pilot-spark-web/spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both are radio groups. Both can respond to keys, and have a radio group that can carry a description and carry a label. | Only this one has a radio group that can respond to keys and show content. Only Rating has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. |
| [DialogPopup](../mui-base-ui/base-ui-react-dialogpopup.md) | @base-ui/react | React | 77.3 | Both can carry a description, respond to keys, carry a label and show content. | Only DialogPopup can be hidden. Not found in DialogPopup: what it is for. |
| [DrawerPopup](../mui-base-ui/base-ui-react-drawerpopup.md) | @base-ui/react | React | 74.7 | Both can carry a description, respond to keys, carry a label and show content. | Only DrawerPopup can be hidden. Not found in DrawerPopup: what it is for. |
| [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) | @rc-component/segmented | React | 76.9 | Both are radio groups. Both can respond to keys and show content, and have a radio group that can carry a label. | Only this one has a radio group that can respond to keys and carry a description. Only TypedSegmented has a radio group that can take focus and run in a set direction, and has a radio button that can respond to keys. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
