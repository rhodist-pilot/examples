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
  curve c["RadioGroup"]{1.0000, 1.0000, 0.9643, 0.0714, 0.8308, 1.0000, 0.7772, 1.0000, 0.7778, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, disabled, by, modelValue, defaultValue, form, name, id, onUpdate:modelValue. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 26. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 322 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    RadioGroup · radix-ui/react-radio-group: [0.32, 0.47]
    Rating: [0.29, 0.40]
    DialogPopup: [0.28, 0.40]
    DrawerPopup: [0.28, 0.36]
    TypedSegmented: [0.28, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SegmentedControl](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol.md) | @spark-ui/components | React | 87.0 | Both are radio groups. Both have a radio group that can respond to keys, carry a description, show content and carry a label. | Only SegmentedControl has a radio group that can be marked invalid and be required, and has room for content in a radio group. |
| [WaRadioGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-waradiogroup.md) | @awesome.me/webawesome | Lit | 74.4 | Both are radio groups. Both have a radio group that can respond to keys, carry a description, show content and carry a label. | Only WaRadioGroup has a radio group that can be pressed and run in a set direction, and has text that can be pressed. |
| [NzSegmented](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsegmented.md) | ng-zorro-antd | Angular | 75.1 | Both are radio groups. Both can show content, and have a radio group that can carry a label. | Only this one has a radio group that can respond to keys, carry a description and show content. Only NzSegmented has a radio group that can take focus, has text that can show content, and has room for content in a radio group. |
| [RadioGroup · @radix-ui/react-radio-group](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroup.md) | @radix-ui/react-radio-group | React | 80.4 | Both are radio groups. Both have a radio group that can show content. | Only this one has a radio group that can respond to keys, carry a description and carry a label. Only RadioGroup · @radix-ui/react-radio-group has a radio group that can be disabled, run in a set direction and be required. |
| [Rating](../rhodist-pilot-spark-web/spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both are radio groups. Both can respond to keys, and have a radio group that can carry a description and carry a label. | Only this one has a radio group that can respond to keys and show content. Only Rating has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. |
| [DialogPopup](../mui-base-ui/base-ui-react-dialogpopup.md) | @base-ui/react | React | 76.4 | Both can carry a description, respond to keys, carry a label and show content. | Only DialogPopup can be hidden. Not found in DialogPopup: what it is for. |
| [DrawerPopup](../mui-base-ui/base-ui-react-drawerpopup.md) | @base-ui/react | React | 73.8 | Both can carry a description, respond to keys, carry a label and show content. | Only DrawerPopup can be hidden. Not found in DrawerPopup: what it is for. |
| [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) | @rc-component/segmented | React | 76.9 | Both are radio groups. Both can respond to keys and show content, and have a radio group that can carry a label. | Only this one has a radio group that can respond to keys and carry a description. Only TypedSegmented has a radio group that can take focus and run in a set direction, and has a radio button that can respond to keys. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
