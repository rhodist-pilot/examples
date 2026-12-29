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
rhodist version: source-104857db1256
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Accessibility

- **Hidden controls.** Some controls are hidden from screen readers, so people using one can't find them. Stop hiding them, or make them non-interactive. _Effort: medium._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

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
