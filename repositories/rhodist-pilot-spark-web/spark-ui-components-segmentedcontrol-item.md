---
name: SegmentedControl.Item
repository: rhodist-pilot/spark-web
source: packages/components/src/segmented-control/SegmentedControlItem.tsx
framework: React
written or installed: written
owner: none
score: 80.7
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - simple functions
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SegmentedControl.Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SegmentedControl.Item
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SegmentedControl.Item"]{0.9464, 1.0000, 0.7619, 0.6625, 0.8000, 0.1667, 0.9250, 0.8819, 1.0000, 0.2500, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SegmentedControl.Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SegmentedControl.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    WaRadio: [0.72, 0.45]
    RadioGroupItemBubbleInput: [0.64, 0.38]
    RadioBubbleInput: [0.64, 0.27]
    RadioTrigger: [0.63, 0.29]
    RadioGroupItem: [0.58, 0.32]
    RatingStar: [0.57, 0.43]
    RadioGroupOption: [0.54, 0.47]
    RadioRoot: [0.53, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one can work in a form and hold a value, and has text that can show content. Only WaRadio has an icon that can draw a picture, and has an icon in text. |
| [RadioGroupItemBubbleInput](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroupitembubbleinput.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both have a radio button that can take focus, be pressed, be disabled and change a value. | Only this one can appear only sometimes, has a radio button that can show content, and has text that can show content. Only RadioGroupItemBubbleInput has a radio button that can be hidden and be required. Not found in RadioGroupItemBubbleInput: what it is made of. |
| [RadioBubbleInput](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiobubbleinput.md) | @radix-ui/react-radio-group | React | 67.1 | Both are radio buttons. Both have a radio button that can take focus, be pressed, be disabled and change a value. | Only this one can appear only sometimes, has a radio button that can show content, and has text that can show content. Only RadioBubbleInput has a radio button that can be hidden and be required. Not found in RadioBubbleInput: what it is made of. |
| [RadioTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can show content, be pressed, be disabled and change a value. | Only this one can work in a form, has a radio button that can take focus, and has text that can show content. |
| [RadioGroupItem](../rhodist-pilot-bits-ui/bits-ui-radiogroupitem.md) | bits-ui | Svelte | 70.1 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one can work in a form and hold a value, and has text that can show content. Only RadioGroupItem has a radio button that can respond to keys and react to focus, and has room for content. |
| [RatingStar](spark-ui-components-ratingstar.md) | @spark-ui/components | React | 76.8 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and change a value. | Only this one can work in a form and hold a value, and has a radio button that can be disabled. Only RatingStar has a radio button that can react to hover, carry a label and respond to keys. |
| [RadioGroupOption](../rhodist-pilot-headlessui/headlessui-vue-radiogroupoption.md) | @headlessui/vue | Vue | 79.1 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one can work in a form and hold a value, and has text that can show content. Only RadioGroupOption has a radio button that can carry a description, carry a label and react to focus. |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | @base-ui/react | React | 78.7 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one has text that can show content, and has text in a radio button. Only RadioRoot has a radio button that can be read-only, be hidden and be required. |
