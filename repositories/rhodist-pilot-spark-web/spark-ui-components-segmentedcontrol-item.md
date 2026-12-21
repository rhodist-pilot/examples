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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, children, className. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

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
