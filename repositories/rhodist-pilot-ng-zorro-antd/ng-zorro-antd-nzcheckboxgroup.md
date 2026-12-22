---
name: NzCheckboxGroup
repository: rhodist-pilot/ng-zorro-antd
source: components/checkbox/checkbox-group.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 77.46
findings:
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - pluralization
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzCheckboxGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCheckboxGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCheckboxGroup"]{1.0000, 1.0000, 0.0000, 0.7400, 0.5952, 0.9167, 1.0000, 0.8000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzName, nzDisabled, nzOptions. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 45114 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8534 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzCheckboxGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCheckboxGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleIcon: [0.43, 0.49]
    Badge.Ribbon: [0.43, 0.45]
    ButtonGroup: [0.43, 0.23]
    ButtonGroupLayout: [0.43, 0.11]
    Field: [0.43, 0.41]
    NzRibbon: [0.43, 0.47]
    StatusButtonGroup: [0.43, 0.22]
    SupportingText: [0.43, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleIcon](../rhodist-pilot-primitives/radix-ui-react-accessible-icon-accessibleicon.md) | @radix-ui/react-accessible-icon | React | 76.7 | Both have text that can show content, and have room for content. | Only AccessibleIcon has text. Not found in either: what it is for. |
| [Badge.Ribbon](../rhodist-pilot-ant-design/antd-badge-ribbon.md) | antd | React | 74.5 | Both have text that can show content, and have room for content. | Only Badge.Ribbon has text. Not found in either: what it is for. |
| [ButtonGroup](../rhodist-pilot-spark-android/spark-catalog-buttongroup.md) | spark-catalog | Jetpack Compose | 61.3 | Both have text that can show content, and have room for content. | Only ButtonGroup has text. Not found in either: what it is for. |
| [ButtonGroupLayout](../rhodist-pilot-spark-android/spark-catalog-buttongrouplayout.md) | spark-catalog | Jetpack Compose | 54.3 | Both have text that can show content, and have room for content. | Only ButtonGroupLayout has text. Not found in either: what it is for. |
| [Field](../rhodist-pilot-known-components/fixture-feature-react-composition-field.md) | @fixture/feature-react-composition | React | 72.0 | Both have text that can show content, and have room for content. | Only Field has text. Not found in either: what it is for. |
| [NzRibbon](ng-zorro-antd-nzribbon.md) | ng-zorro-antd | Angular | 75.6 | Both have text that can show content, and have room for content. | Only NzRibbon has text. Not found in either: what it is for. |
| [StatusButtonGroup](../rhodist-pilot-spark-android/spark-catalog-statusbuttongroup.md) | spark-catalog | Jetpack Compose | 60.9 | Both have text that can show content, and have room for content. | Only StatusButtonGroup has text. Not found in either: what it is for. |
| [SupportingText](../rhodist-pilot-spark-android/spark-supportingtext.md) | spark | Jetpack Compose | 63.1 | Both have text that can show content, and have room for content. | Only SupportingText has text. Not found in either: what it is for. |
