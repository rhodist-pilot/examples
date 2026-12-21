---
name: RadioGroup
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/radio-group/radio-group.vue
framework: Vue
written or installed: written
owner: none
score: 58.82
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - no known vulnerabilities
  - pluralization
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RadioGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["RadioGroup"]{1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.3200, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["RadioGroup · @headlessui/vue"] --> c["RadioGroup · playground-vue"]
  p1["RadioGroupOption"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RadioGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroupOption: [0.40, 0.84]
    RadioGroupItem: [0.31, 0.69]
    Rating: [0.28, 0.80]
    TypedSegmented: [0.28, 0.80]
    A11yRating: [0.27, 0.56]
    WaRadio: [0.27, 0.82]
    RatingStar: [0.26, 0.80]
    RadioRoot: [0.26, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioGroupOption](headlessui-vue-radiogroupoption.md) | @headlessui/vue | Vue | 79.1 | Both have a radio button that can carry a description, carry a label, react to focus and show content. | Only this one has a radio group that can respond to keys, carry a description and show content. Only RadioGroupOption has a radio button. Not found in this one: what it is for. |
| [RadioGroupItem](../rhodist-pilot-bits-ui/bits-ui-radiogroupitem.md) | bits-ui | Svelte | 70.1 | Both have a radio button that can react to focus, show content, take focus and be pressed. | Only this one has a radio button that can carry a description, and has a radio group that can respond to keys and carry a description. Only RadioGroupItem has a radio button that can respond to keys, and has room for content in a radio button. Not found in this one: what it is for. |
| [Rating](../rhodist-pilot-spark-web/spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both have a radio group that can carry a description and carry a label, and have a radio button that can carry a label and show content. | Only this one has a radio button that can carry a description, and has a radio group that can respond to keys and show content. Only Rating has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Not found in this one: what it is for. |
| [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) | @rc-component/segmented | React | 76.9 | Both have a radio group that can carry a label, and have a radio button that can react to focus, be disabled and change a value. | Only this one has a radio button that can carry a description, and has a radio group that can respond to keys and carry a description. Only TypedSegmented has a radio group that can take focus and run in a set direction, and has a radio button that can respond to keys. Not found in this one: what it is for. |
| [A11yRating](../rhodist-pilot-spark-web/spark-a11yrating.md) | spark | React | 62.5 | Both have a radio group that can carry a description and carry a label, and have a radio button that can carry a label and show content. | Only this one has a radio button that can carry a description, and has a radio group that can respond to keys and show content. Only A11yRating has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Not found in this one: what it is for. |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one has a radio button that can carry a description, and has a radio group that can respond to keys and carry a description. Only WaRadio has room for content in a radio button, text in a radio button and a radio button. Not found in this one: what it is for. |
| [RatingStar](../rhodist-pilot-spark-web/spark-ui-components-ratingstar.md) | @spark-ui/components | React | 76.8 | Both have a radio button that can carry a label, show content, take focus and be pressed. | Only this one has a radio button that can carry a description, and has a radio group that can respond to keys and carry a description. Only RatingStar has a radio button that can react to hover and respond to keys, and has room for content in a radio button. Not found in this one: what it is for. |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | @base-ui/react | React | 78.7 | Both have a radio button that can carry a label, react to focus, show content and take focus. | Only this one has a radio button that can carry a description, and has a radio group that can respond to keys and carry a description. Only RadioRoot has a radio button that can be read-only, be hidden and be required. Not found in this one: what it is for. |
