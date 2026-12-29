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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, onClick, onKeyDown, onMouseEnter, ref, size, disabled, readOnly, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
