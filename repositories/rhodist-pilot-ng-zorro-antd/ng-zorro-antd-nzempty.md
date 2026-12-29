---
name: NzEmpty
repository: rhodist-pilot/ng-zorro-antd
source: components/empty/empty.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 70.95
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - state coverage
  - translatable text
  - tree shakability
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzEmpty

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzEmpty
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzEmpty"]{1.0000, 1.0000, 0.8667, 0.0000, 0.4400, 0.5952, 0.9167, 1.0000, 0.5000, 0.1667, 0.7500, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzNotFoundImage, nzNotFoundContent, nzNotFoundFooter. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 76.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-empty-default"] --> c["NzEmpty"]
  p1["nz-empty-simple"] --> c
  c --> u0["NzEmbedEmpty"]
```

**Components built on NzEmpty**

- [NzEmbedEmpty](ng-zorro-antd-nzembedempty.md)

## Similarity

```mermaid
quadrantChart
    title NzEmpty
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzEmpty: [0.93, 0.50] radius: 8, color: #1a7f37
    EmptyExamplesState: [0.46, 0.44]
    RatingSimple: [0.46, 0.79]
    RatingSimpleLarge: [0.46, 0.79]
    RatingSimpleSample: [0.46, 0.21]
    SparkRatingSmall: [0.46, 0.70]
    NzEmbedEmpty: [0.44, 0.44]
    NzListEmpty: [0.44, 0.44]
    NzList: [0.43, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [EmptyExamplesState](../rhodist-pilot-spark-android/spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Only this one has text that can show content, and has an icon that can draw a picture. Not found in either: what it is for. |
| [RatingSimple](../rhodist-pilot-spark-android/spark-ratingsimple.md) | spark | Jetpack Compose | 88.5 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Only this one has text that can show content, and has an icon that can draw a picture. Not found in either: what it is for. |
| [RatingSimpleLarge](../rhodist-pilot-spark-android/spark-ratingsimplelarge.md) | spark | Jetpack Compose | 88.4 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Only this one has text that can show content, and has an icon that can draw a picture. Not found in either: what it is for. |
| [RatingSimpleSample](../rhodist-pilot-spark-android/spark-catalog-ratingsimplesample.md) | spark-catalog | Jetpack Compose | 53.3 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Only this one has text that can show content, and has an icon that can draw a picture. Not found in either: what it is for. |
| [SparkRatingSmall](../rhodist-pilot-spark-android/spark-sparkratingsmall.md) | spark | Jetpack Compose | 82.9 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Only this one has text that can show content, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NzEmbedEmpty](ng-zorro-antd-nzembedempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only NzEmbedEmpty can appear elsewhere on the page. Not found in either: what it is for. |
| [NzListEmpty](ng-zorro-antd-nzlistempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only NzListEmpty can appear elsewhere on the page. Not found in either: what it is for. |
| [NzList](ng-zorro-antd-nzlist.md) | ng-zorro-antd | Angular | 71.6 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only NzList can appear elsewhere on the page, and has room for content. Not found in either: what it is for. |
