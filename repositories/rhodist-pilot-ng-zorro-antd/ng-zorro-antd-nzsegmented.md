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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzBlock, nzDisabled, nzOptions, nzVertical, nzShape, nzSize, onNzValueChange. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 62478 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 86.0 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10986 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 10 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzDisabled. _Effort: medium._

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
    RadioGroup · radix-ui/react-radio-group: [0.26, 0.59]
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
| [RadioGroup · @radix-ui/react-radio-group](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroup.md) | @radix-ui/react-radio-group | React | 80.4 | Both are radio groups. Both can take focus and show content, and have a radio group. | Only this one can appear only sometimes, has a radio group that can carry a label, and has room for content in a radio group. Only RadioGroup · @radix-ui/react-radio-group has a radio group that can be disabled, run in a set direction and be required. |
| [Rating](../rhodist-pilot-spark-web/spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both are radio groups. Both can take focus, have a radio group that can carry a label, and have text that can show content. | Only this one has a radio group that can take focus, and has room for content in a radio group. Only Rating has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. |
| [RangeSliderImpl](../compose-material3/material3-rangesliderimpl.md) | material3 | Jetpack Compose | 68.0 | Both can take focus, carry a label and show content. | Only this one can appear only sometimes. Only RangeSliderImpl has room for content. Not found in RangeSliderImpl: what it is for. |
