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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
