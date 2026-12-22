---
name: SegmentedControl
repository: rhodist-pilot/spark-web
source: packages/components/src/segmented-control/SegmentedControl.tsx
framework: React
written or installed: written
owner: none
score: 86.97
findings:
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SegmentedControl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SegmentedControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SegmentedControl"]{1.0000, 1.0000, 0.8571, 0.9063, 0.8000, 0.1667, 0.9042, 0.8819, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className, children. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["SegmentedControlContext"] --> c["SegmentedControl"]
```

## Similarity

```mermaid
quadrantChart
    title SegmentedControl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SegmentedControl: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroup · headlessui/vue: [0.61, 0.42]
    WaRadioGroup: [0.47, 0.29]
    Rating: [0.38, 0.33]
    NzSegmented: [0.37, 0.30]
    RadioGroup · bits-ui: [0.36, 0.28]
    RadioGroup · radix-ui/react-radio-group: [0.35, 0.41]
    TypedSegmented: [0.27, 0.33]
    A11yRating: [0.20, 0.09]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioGroup · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-radiogroup.md) | @headlessui/vue | Vue | 82.3 | Both are radio groups. Both have a radio group that can respond to keys, carry a description, show content and carry a label. | Only this one has a radio group that can be marked invalid and be required, and has room for content in a radio group. |
| [WaRadioGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-waradiogroup.md) | @awesome.me/webawesome | Lit | 74.4 | Both are radio groups. Both have a radio group that can respond to keys, carry a description, show content and carry a label. | Only this one has a radio group that can be marked invalid and be required. Only WaRadioGroup has a radio group that can be pressed and run in a set direction, and has text that can be pressed. |
| [Rating](spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both are radio groups. Both have a radio group that can be marked invalid, be required, carry a description and carry a label. | Only this one has a radio group that can respond to keys and show content, and has room for content in a radio group. Only Rating has a radio group that can react to hover, and has a radio button that can react to hover and carry a label. |
| [NzSegmented](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsegmented.md) | ng-zorro-antd | Angular | 75.1 | Both are radio groups. Both can show content, have a radio group that can carry a label, and have room for content in a radio group. | Only this one has a radio group that can be marked invalid, respond to keys and be required. Only NzSegmented can appear only sometimes, has a radio group that can take focus, and has text that can show content. |
| [RadioGroup · bits-ui](../rhodist-pilot-bits-ui/bits-ui-radiogroup.md) | bits-ui | Svelte | 73.8 | Both are radio groups. Both have a radio group that can be required and show content, and have room for content in a radio group. | Only this one has a radio group that can be marked invalid, respond to keys and carry a description. Only RadioGroup · bits-ui has a radio group that can be read-only and be disabled, and has a text field that can be hidden. |
| [RadioGroup · @radix-ui/react-radio-group](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroup.md) | @radix-ui/react-radio-group | React | 81.8 | Both are radio groups. Both have a radio group that can be required and show content. | Only this one has a radio group that can be marked invalid, respond to keys and carry a description. Only RadioGroup · @radix-ui/react-radio-group can react to focus, and has a radio group that can be disabled and run in a set direction. |
| [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) | @rc-component/segmented | React | 76.9 | Both are radio groups. Both can respond to keys and show content, and have a radio group that can carry a label. | Only this one has a radio group that can be marked invalid, respond to keys and be required. Only TypedSegmented has a radio group that can take focus and run in a set direction, and has a radio button that can respond to keys. |
| [A11yRating](spark-a11yrating.md) | spark | React | 62.5 | Both have a radio group that can be marked invalid, be required, carry a description and carry a label. | This one is a radio group and A11yRating is a region. Only this one has a radio group that can respond to keys and show content, and has room for content in a radio group. Only A11yRating has a radio group that can react to hover, and has a radio button that can react to hover and carry a label. |
