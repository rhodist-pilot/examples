---
name: App
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/App.vue
framework: Vue
written or installed: written
owner: none
score: 57.7
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# App

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title App
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["App"]{1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 149.3 KB of code from outside its repository, mostly from vue-router. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["KeyCaster"] --> c["App"]
  p1["Layout"] --> c
```

## Similarity

```mermaid
quadrantChart
    title App
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    App: [0.93, 0.50] radius: 8, color: #1a7f37
    Layout: [0.49, 0.47]
    LayoutChrome: [0.18, 0.42]
    A11yIcon: [0.17, 0.50]
    RootLayout: [0.16, 0.48]
    A11yRatingDisplay: [0.15, 0.58]
    A11yRadioGroup: [0.11, 0.45]
    NavBottom: [0.11, 0.64]
    Card: [0.11, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Layout](playground-vue-layout.md) | playground-vue | Vue | 55.7 | Both can appear only sometimes, have a main that can show content, and have an icon in a region and text in a region. | Only Layout has room for content in a main. Not found in either: what it is for. |
| [LayoutChrome](playground-react-layoutchrome.md) | playground-react | React | 53.0 | Both can appear only sometimes, have a main that can show content, and have text in a region and a region. | Only this one has an icon in a region. Only LayoutChrome has a link that can react to hover, be pressed and show content. Not found in either: what it is for. |
| [A11yIcon](../rhodist-pilot-spark-web/spark-a11yicon.md) | spark | React | 57.5 | Both can appear only sometimes, and have an icon in a region, text in a region and a region. | Only this one has a main that can show content. Only A11yIcon has text that can show content. Not found in this one: what it is for. |
| [RootLayout](playground-react-rootlayout.md) | playground-react | React | 56.3 | Both can appear only sometimes, have a main that can show content, and have text in a region and a region. | Only this one has an icon in a region. Only RootLayout has a link that can react to hover, be pressed and show content. Not found in either: what it is for. |
| [A11yRatingDisplay](../rhodist-pilot-spark-web/spark-a11yratingdisplay.md) | spark | React | 62.5 | Both can appear only sometimes, and have an icon in a region, text in a region and a region. | Only this one has a main that can show content. Only A11yRatingDisplay has text that can show content, and has room for content in a region and room for content in text. Not found in this one: what it is for. |
| [A11yRadioGroup](../rhodist-pilot-spark-web/spark-a11yradiogroup.md) | spark | React | 54.6 | Both can appear only sometimes and show content, and have text in a region and a region. | Only this one has a main that can show content, and has an icon in a region. Only A11yRadioGroup has room for content in a region and room for content in text. Not found in this one: what it is for. |
| [NavBottom](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-navbottom.md) | ng-zorro-antd | Angular | 66.0 | Both can appear only sometimes and show content, and have a region. | Only this one has an icon that can draw a picture, and has a main. Only NavBottom can go somewhere. Not found in this one: what it is for. |
| [Card](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) | spark | Jetpack Compose | 91.8 | Both can appear only sometimes and show content. | Only this one has an icon in a region, text in a region and a region. Only Card has room for content. Not found in either: what it is for. |
