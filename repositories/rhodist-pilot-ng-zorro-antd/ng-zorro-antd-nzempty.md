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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzNotFoundImage, nzNotFoundContent, nzNotFoundFooter. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 75987 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12919 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
