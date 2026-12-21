---
name: Rating
repository: rhodist-pilot/spark-web
source: packages/components/src/rating/Rating.tsx
framework: React
written or installed: written
owner: none
score: 76.57
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - exposed controls
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - pluralization
  - simple functions
  - small dependency tree
  - translatable text
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Rating

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Rating
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Rating"]{0.8750, 1.0000, 0.8625, 0.7898, 0.8000, 0.1667, 0.8042, 0.8819, 0.0000, 0.2273, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Accessibility

- **Exposed controls.** Remove what hides the control from assistive technology, or stop it being interactive. _Effort: medium._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RatingStar"] --> c["Rating"]
  c --> u0["A11yRating"]
```

**Components built on Rating**

- [A11yRating](spark-a11yrating.md)

## Similarity

```mermaid
quadrantChart
    title Rating
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Rating: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRating: [0.66, 0.27]
    TypedSegmented: [0.40, 0.51]
    RatingStar: [0.39, 0.50]
    SegmentedControl: [0.38, 0.67]
    WaRadioGroup: [0.30, 0.46]
    RadioGroup · headlessui/vue: [0.29, 0.60]
    RadioRoot: [0.29, 0.54]
    RadioGroup · bits-ui: [0.28, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yRating](spark-a11yrating.md) | spark | React | 62.5 | Both have a radio group that can react to hover, be marked invalid and be required, and have a radio button that can react to hover. | This one is a radio group and A11yRating is a region. Only A11yRating has a radio group in a region. |
| [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) | @rc-component/segmented | React | 76.9 | Both are radio groups. Both have a radio button that can respond to keys, change a value and be on or off, and have a radio group that can carry a label. | Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only TypedSegmented has a radio group that can take focus and run in a set direction, and has a radio button that can react to focus. |
| [RatingStar](spark-ui-components-ratingstar.md) | @spark-ui/components | React | 76.8 | Both have a radio button that can react to hover, carry a label, respond to keys and show content. | This one is a radio group and RatingStar is a radio button. Only this one has a radio group that can react to hover, be marked invalid and be required. Only RatingStar has room for content in a radio button. |
| [SegmentedControl](spark-ui-components-segmentedcontrol.md) | @spark-ui/components | React | 87.0 | Both are radio groups. Both have a radio group that can be marked invalid, be required, carry a description and carry a label. | Only this one has a radio group that can react to hover, and has a radio button that can react to hover and carry a label. Only SegmentedControl has a radio group that can respond to keys and show content, and has room for content in a radio group. |
| [WaRadioGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-waradiogroup.md) | @awesome.me/webawesome | Lit | 74.4 | Both are radio groups. Both can respond to keys, have a radio group that can carry a description and carry a label, and have text that can show content. | Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only WaRadioGroup has a radio group that can be pressed, run in a set direction and respond to keys. |
| [RadioGroup · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-radiogroup.md) | @headlessui/vue | Vue | 82.3 | Both are radio groups. Both can respond to keys, and have a radio group that can carry a description and carry a label. | Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only RadioGroup · @headlessui/vue has a radio group that can respond to keys and show content. |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | @base-ui/react | React | 78.7 | Both have a radio button that can carry a label, respond to keys, show content and take focus. | This one is a radio group and RadioRoot is a radio button. Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only RadioRoot has a radio button that can be read-only, react to focus and be disabled. |
| [RadioGroup · bits-ui](../rhodist-pilot-bits-ui/bits-ui-radiogroup.md) | bits-ui | Svelte | 73.8 | Both are radio groups. Both can be on or off, hold a value and change a value, and have a radio group that can be required. | Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only RadioGroup · bits-ui has a radio group that can be read-only, be disabled and show content. |
