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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 156413 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 29667 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 1.1 KB of code from outside its repository, most of it from nanoid. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withHint / withLabel. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: hint, label. _Effort: medium._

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
