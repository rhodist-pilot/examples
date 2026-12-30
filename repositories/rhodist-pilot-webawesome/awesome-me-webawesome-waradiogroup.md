---
name: WaRadioGroup
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/radio-group/radio-group.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 74.43
findings:
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - labels from page
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - ssr compatibility
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaRadioGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaRadioGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaRadioGroup"]{0.8750, 1.0000, 0.8952, 0.2857, 0.8000, 0.1667, 0.8667, 0.5000, 1.0000, 0.5000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 156.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 29.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 1.1 KB of code from outside its repository, mostly from nanoid. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: withHint / withLabel. Combine them into a single input that lists the options. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: hint, label. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaRadioGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaRadioGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroup · headlessui/vue: [0.52, 0.63]
    SegmentedControl: [0.47, 0.71]
    TypedSegmented: [0.37, 0.54]
    RadioGroup · radix-ui/react-radio-group: [0.35, 0.62]
    NzSegmented: [0.33, 0.51]
    Rating: [0.30, 0.54]
    RadioGroup · bits-ui: [0.27, 0.49]
    Tag: [0.22, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioGroup · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-radiogroup.md) | @headlessui/vue | Vue | 82.3 | Both are radio groups. Both have a radio group that can respond to keys, carry a description, show content and carry a label. | Only this one has a radio group that can be pressed and run in a set direction, and has text that can be pressed. |
| [SegmentedControl](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol.md) | @spark-ui/components | React | 87.0 | Both are radio groups. Both have a radio group that can respond to keys, carry a description, show content and carry a label. | Only this one has a radio group that can be pressed and run in a set direction, and has text that can be pressed. Only SegmentedControl has a radio group that can be marked invalid and be required. |
| [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) | @rc-component/segmented | React | 76.9 | Both are radio groups. Both can respond to keys, have a radio group that can run in a set direction and carry a label, and have text that can be pressed. | Only this one has a radio group that can be pressed, respond to keys and carry a description. Only TypedSegmented has a radio group that can take focus, and has a radio button that can respond to keys and react to focus. |
| [RadioGroup · @radix-ui/react-radio-group](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroup.md) | @radix-ui/react-radio-group | React | 81.8 | Both are radio groups. Both can be pressed, and have a radio group that can run in a set direction and show content. | Only this one has a radio group that can respond to keys, carry a description and carry a label. Only RadioGroup · @radix-ui/react-radio-group can react to focus, and has a radio group that can be disabled and be required. |
| [NzSegmented](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsegmented.md) | ng-zorro-antd | Angular | 75.1 | Both are radio groups. Both have a radio group that can carry a label, have text that can show content, and have room for content in a radio group. | Only this one has a radio group that can be pressed, run in a set direction and respond to keys. Only NzSegmented can appear only sometimes, and has a radio group that can take focus. |
| [Rating](../rhodist-pilot-spark-web/spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both are radio groups. Both can respond to keys, have a radio group that can carry a description and carry a label, and have text that can show content. | Only this one has a radio group that can be pressed, run in a set direction and respond to keys. Only Rating has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. |
| [RadioGroup · bits-ui](../rhodist-pilot-bits-ui/bits-ui-radiogroup.md) | bits-ui | Svelte | 73.8 | Both are radio groups. Both can be hidden, have a radio group that can show content, and have room for content in a radio group. | Only this one has a radio group that can be pressed, run in a set direction and respond to keys. Only RadioGroup · bits-ui has a radio group that can be read-only, be disabled and be required. |
| [Tag](../rhodist-pilot-naive-ui/naive-ui-tag.md) | naive-ui | Vue | 67.2 | Both can carry a label, and have text that can be pressed, be hidden and show content. | Only this one has a radio group that can run in a set direction, respond to keys and carry a description. Only Tag can react to hover, and has text that can be disabled and carry a label. Not found in Tag: what it is for. |
