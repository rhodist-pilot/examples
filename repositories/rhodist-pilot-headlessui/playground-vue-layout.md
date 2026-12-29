---
name: Layout
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/Layout.vue
framework: Vue
written or installed: written
owner: none
score: 55.73
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Layout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Layout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Layout"]{1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["KeyCaster"] --> c["Layout"]
  c --> u0["App"]
```

**Components built on Layout**

- [App](playground-vue-app.md)

## Similarity

```mermaid
quadrantChart
    title Layout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Layout: [0.93, 0.50] radius: 8, color: #1a7f37
    App: [0.49, 0.53]
    LayoutChrome: [0.20, 0.45]
    RootLayout: [0.17, 0.51]
    A11yIcon: [0.15, 0.53]
    A11yRatingDisplay: [0.14, 0.61]
    Card · spark: [0.11, 0.97]
    Card · spark: [0.11, 0.97]
    ColorInput: [0.11, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [App](playground-vue-app.md) | playground-vue | Vue | 57.7 | Both can appear only sometimes, have a main that can show content, and have an icon in a region and text in a region. | Only this one has room for content in a main. Not found in either: what it is for. |
| [LayoutChrome](playground-react-layoutchrome.md) | playground-react | React | 53.0 | Both can appear only sometimes, have a main that can show content, and have room for content in a main and text in a region. | Only this one has an icon in a region. Only LayoutChrome has a link that can react to hover, be pressed and show content. Not found in either: what it is for. |
| [RootLayout](playground-react-rootlayout.md) | playground-react | React | 56.3 | Both can appear only sometimes, have a main that can show content, and have room for content in a main and text in a region. | Only this one has an icon in a region. Only RootLayout has a link that can react to hover, be pressed and show content. Not found in either: what it is for. |
| [A11yIcon](../rhodist-pilot-spark-web/spark-a11yicon.md) | spark | React | 57.5 | Both can appear only sometimes, and have an icon in a region, text in a region and a region. | Only this one has a main that can show content, and has room for content in a main. Only A11yIcon has text that can show content. Not found in this one: what it is for. |
| [A11yRatingDisplay](../rhodist-pilot-spark-web/spark-a11yratingdisplay.md) | spark | React | 62.5 | Both can appear only sometimes, and have an icon in a region, text in a region and a region. | Only this one has a main that can show content, and has room for content in a main. Only A11yRatingDisplay has text that can show content, and has room for content in a region and room for content in text. Not found in this one: what it is for. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) | spark | Jetpack Compose | 91.8 | Both can appear only sometimes and show content. | Only this one has room for content in a main, an icon in a region and text in a region. Only Card · spark has room for content. Not found in either: what it is for. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) | spark | Jetpack Compose | 90.9 | Both can appear only sometimes and show content. | Only this one has room for content in a main, an icon in a region and text in a region. Only Card · spark has room for content. Not found in either: what it is for. |
| [ColorInput](../rhodist-pilot-ant-design/antd-colorinput.md) | antd | React | 65.9 | Both can appear only sometimes and show content. | Only this one has room for content in a main, an icon in a region and text in a region. Only ColorInput has room for content. Not found in either: what it is for. |
