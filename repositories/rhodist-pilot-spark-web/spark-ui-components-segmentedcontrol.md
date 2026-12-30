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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: ref, className, children. Say what each one controls, which values it accepts and its default. _Effort: small._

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
