---
name: NzSegmented
repository: rhodist-pilot/ng-zorro-antd
source: components/segmented/segmented.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 75.12
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - loading state handling
  - null tolerance
  - pluralization
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzSegmented

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSegmented
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSegmented"]{1.0000, 1.0000, 0.9439, 0.0357, 0.3385, 0.5952, 0.9167, 1.0000, 0.8000, 0.3500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: nzBlock, nzDisabled, nzOptions, nzVertical, nzShape, nzSize, onNzValueChange. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 62.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 86.0 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 10 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzDisabled. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzSegmented
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSegmented: [0.93, 0.50] radius: 8, color: #1a7f37
    SegmentedControl: [0.37, 0.70]
    RadioGroup · headlessui/vue: [0.35, 0.62]
    TypedSegmented: [0.33, 0.53]
    WaRadioGroup: [0.33, 0.49]
    RadioGroup · bits-ui: [0.30, 0.48]
    RadioGroup · radix-ui/react-radio-group: [0.26, 0.61]
    Rating: [0.25, 0.52]
    RangeSliderImpl: [0.23, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SegmentedControl](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol.md) | @spark-ui/components | React | 87.0 | Both are radio groups. Both can show content, have a radio group that can carry a label, and have room for content in a radio group. | Only this one can appear only sometimes, has a radio group that can take focus, and has text that can show content. Only SegmentedControl has a radio group that can be marked invalid, respond to keys and be required. |
| [RadioGroup · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-radiogroup.md) | @headlessui/vue | Vue | 82.3 | Both are radio groups. Both can show content, and have a radio group that can carry a label. | Only this one has a radio group that can take focus, has text that can show content, and has room for content in a radio group. Only RadioGroup · @headlessui/vue has a radio group that can respond to keys, carry a description and show content. |
| [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) | @rc-component/segmented | React | 76.9 | Both are radio groups. Both can show content, and have a radio group that can take focus and carry a label. | Only this one can appear only sometimes. Only TypedSegmented has a radio group that can run in a set direction, and has a radio button that can respond to keys and react to focus. |
| [WaRadioGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-waradiogroup.md) | @awesome.me/webawesome | Lit | 74.4 | Both are radio groups. Both have a radio group that can carry a label, have text that can show content, and have room for content in a radio group. | Only this one can appear only sometimes, and has a radio group that can take focus. Only WaRadioGroup has a radio group that can be pressed, run in a set direction and respond to keys. |
| [RadioGroup · bits-ui](../rhodist-pilot-bits-ui/bits-ui-radiogroup.md) | bits-ui | Svelte | 73.8 | Both are radio groups. Both can take focus and appear only sometimes, and have room for content in a radio group and a radio group. | Only this one has a radio group that can take focus and carry a label, and has text that can show content. Only RadioGroup · bits-ui has a radio group that can be read-only, be disabled and be required. |
| [RadioGroup · @radix-ui/react-radio-group](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroup.md) | @radix-ui/react-radio-group | React | 81.8 | Both are radio groups. Both can take focus and show content, and have a radio group. | Only this one can appear only sometimes, has a radio group that can carry a label, and has room for content in a radio group. Only RadioGroup · @radix-ui/react-radio-group has a radio group that can be disabled, run in a set direction and be required. |
| [Rating](../rhodist-pilot-spark-web/spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both are radio groups. Both can take focus, have a radio group that can carry a label, and have text that can show content. | Only this one has a radio group that can take focus, and has room for content in a radio group. Only Rating has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. |
| [RangeSliderImpl](../compose-material3/material3-rangesliderimpl.md) | material3 | Jetpack Compose | 68.0 | Both can take focus, carry a label and show content. | Only this one can appear only sometimes. Only RangeSliderImpl has room for content. Not found in RangeSliderImpl: what it is for. |
