---
name: NzList
repository: rhodist-pilot/ng-zorro-antd
source: components/list/list.component.ts
framework: Angular
written or installed: written
owner: "@cipchk"
score: 71.59
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzList"]{1.0000, 0.7708, 0.0000, 0.4400, 0.5952, 0.9167, 1.0000, 0.8000, 0.5577, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzDataSource, nzBordered, nzGrid, nzHeader, nzFooter, nzItemLayout, nzRenderItem, nzLoading, nzLoadMore, nzPagination, nzSize, nzSplit, nzNoResult. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 137.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 22.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzBordered, nzLoading, nzSplit. Add a type to each one. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-list-empty"] --> c["NzList"]
  p1["nz-list-footer"] --> c
  p2["nz-list-header"] --> c
  p3["nz-list-pagination"] --> c
  p4["nz-spin"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzList: [0.93, 0.50] radius: 8, color: #1a7f37
    NzEmbedEmpty: [0.51, 0.43]
    NzListEmpty: [0.51, 0.43]
    NzEmpty: [0.43, 0.49]
    NzTbody: [0.41, 0.47]
    EmptyExamplesState: [0.37, 0.43]
    RatingSimple: [0.37, 0.78]
    RatingSimpleLarge: [0.37, 0.78]
    RatingSimpleSample: [0.37, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzEmbedEmpty](ng-zorro-antd-nzembedempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has room for content. Not found in either: what it is for. |
| [NzListEmpty](ng-zorro-antd-nzlistempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has room for content. Not found in either: what it is for. |
| [NzEmpty](ng-zorro-antd-nzempty.md) | ng-zorro-antd | Angular | 71.0 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one can appear elsewhere on the page, and has room for content. Not found in either: what it is for. |
| [NzTbody](ng-zorro-antd-nztbody.md) | ng-zorro-antd | Angular | 70.0 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has text and room for content. Only NzTbody has a row group that can show content, and has an icon in a row and an image in a row. Not found in this one: what it is for. |
| [EmptyExamplesState](../rhodist-pilot-spark-android/spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Only this one can appear elsewhere on the page, and has text that can show content. Not found in either: what it is for. |
| [RatingSimple](../rhodist-pilot-spark-android/spark-ratingsimple.md) | spark | Jetpack Compose | 88.5 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Only this one can appear elsewhere on the page, and has text that can show content. Not found in either: what it is for. |
| [RatingSimpleLarge](../rhodist-pilot-spark-android/spark-ratingsimplelarge.md) | spark | Jetpack Compose | 88.4 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Only this one can appear elsewhere on the page, and has text that can show content. Not found in either: what it is for. |
| [RatingSimpleSample](../rhodist-pilot-spark-android/spark-catalog-ratingsimplesample.md) | spark-catalog | Jetpack Compose | 53.3 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text. | Only this one can appear elsewhere on the page, and has text that can show content. Not found in either: what it is for. |
