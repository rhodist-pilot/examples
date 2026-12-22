---
name: RatingStar
repository: rhodist-pilot/spark-web
source: packages/components/src/rating/RatingStar.tsx
framework: React
written or installed: written
owner: none
score: 76.76
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - small dependency tree
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# RatingStar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingStar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["RatingStar"]{0.8800, 1.0000, 0.6893, 0.6394, 0.8000, 0.1667, 0.9167, 0.8819, 1.0000, 0.1667, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 10 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, onClick, onKeyDown, onMouseEnter, ref, size, disabled, readOnly, children. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["RatingStar"]
  p1["StarFill"] --> c
  p2["StarOutline"] --> c
  c --> u0["Rating"]
```

**Components built on RatingStar**

- [Rating](spark-ui-components-rating.md)

## Similarity

```mermaid
quadrantChart
    title RatingStar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingStar: [0.93, 0.50] radius: 8, color: #1a7f37
    WaRadio: [0.57, 0.52]
    SegmentedControl.Item: [0.57, 0.57]
    RadioGroupItem: [0.57, 0.39]
    RadioGroupOption: [0.49, 0.54]
    RadioRoot: [0.46, 0.53]
    RadioTrigger: [0.42, 0.36]
    RadioGroupItemTrigger: [0.40, 0.44]
    Star: [0.40, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and change a value. | Only this one has a radio button that can react to hover, carry a label and respond to keys. Only WaRadio has a radio button that can be disabled, and has an icon in text. |
| [SegmentedControl.Item](spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and change a value. | Only this one has a radio button that can react to hover, carry a label and respond to keys. Only SegmentedControl.Item can work in a form and hold a value, and has a radio button that can be disabled. |
| [RadioGroupItem](../rhodist-pilot-bits-ui/bits-ui-radiogroupitem.md) | bits-ui | Svelte | 70.1 | Both are radio buttons. Both have a radio button that can respond to keys, show content, take focus and be pressed. | Only this one has a radio button that can react to hover and carry a label, and has text that can show content. Only RadioGroupItem has a radio button that can react to focus and be disabled, and has room for content. |
| [RadioGroupOption](../rhodist-pilot-headlessui/headlessui-vue-radiogroupoption.md) | @headlessui/vue | Vue | 79.1 | Both are radio buttons. Both have a radio button that can carry a label, show content, take focus and be pressed. | Only this one has a radio button that can react to hover and respond to keys, and has text that can show content. Only RadioGroupOption has a radio button that can carry a description, react to focus and be disabled. |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | @base-ui/react | React | 78.7 | Both are radio buttons. Both have a radio button that can carry a label, respond to keys, show content and take focus. | Only this one has a radio button that can react to hover, has text that can show content, and has room for content in a radio button. Only RadioRoot has a radio button that can be read-only, be hidden and be required. |
| [RadioTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can show content, be pressed, change a value and be on or off. | Only this one has a radio button that can react to hover, carry a label and respond to keys. Only RadioTrigger has a radio button that can hold a value and be disabled. |
| [RadioGroupItemTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroupitemtrigger.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both have a radio button that can show content, be pressed, change a value and be on or off. | Only this one has a radio button that can react to hover, carry a label and respond to keys. Only RadioGroupItemTrigger has a radio button that can hold a value and be disabled, and has text that can react to focus. |
| [Star](../react-component-rate/rc-component-rate-star.md) | @rc-component/rate | React | 71.8 | Both have a radio button that can react to hover, respond to keys, take focus and be pressed. | This one is a radio button and Star is a list item. Only this one has a radio button that can carry a label, show content and change a value. Only Star has a radio button in a list item. |
