---
name: NzProgress
repository: rhodist-pilot/ng-zorro-antd
source: components/progress/progress.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 67.57
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzProgress

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzProgress
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzProgress"]{1.0000, 0.8200, 0.0000, 0.4000, 0.5952, 0.7186, 1.0000, 0.8000, 0.3215, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzShowInfo, nzWidth, nzStrokeColor, nzSize, nzFormat, nzSuccessPercent, nzPercent, nzStrokeWidth, nzGapDegree, nzStatus, nzType, nzGapPosition, nzStrokeLinecap, nzSteps. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 51562 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9650 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 25. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 338 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### API Design

- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzWidth. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["NzProgress"] --> u0["NzCheckListContent"]
  c --> u1["NzStep"]
  c --> u2["NzUploadList"]
```

**Components built on NzProgress**

- [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md)
- [NzStep](ng-zorro-antd-nzstep.md)
- [NzUploadList](ng-zorro-antd-nzuploadlist.md)

## Similarity

```mermaid
quadrantChart
    title NzProgress
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzProgress: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingDisplay.Stars: [0.43, 0.60]
    RatingDisplayStar: [0.43, 0.55]
    Callout: [0.41, 0.41]
    FormField.StateMessage: [0.41, 0.65]
    Select.Trigger: [0.41, 0.65]
    Arrow: [0.40, 0.48]
    FloatingLayerArrow: [0.40, 0.40]
    MenuArrow: [0.40, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingDisplay.Stars](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-stars.md) | @spark-ui/components | React | 73.5 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only RatingDisplay.Stars has an icon that can show content. Not found in either: what it is for. |
| [RatingDisplayStar](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplaystar.md) | @spark-ui/components | React | 70.5 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only RatingDisplayStar has an icon that can show content. Not found in either: what it is for. |
| [Callout](../rhodist-pilot-spark-web/spark-callout.md) | spark | React | 62.3 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only Callout has an icon that can show content, and has room for content. Not found in either: what it is for. |
| [FormField.StateMessage](../rhodist-pilot-spark-web/spark-ui-components-formfield-statemessage.md) | @spark-ui/components | React | 76.7 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only FormField.StateMessage has an icon that can show content, and has room for content. Not found in this one: what it is for. |
| [Select.Trigger](../rhodist-pilot-spark-web/spark-ui-components-select-trigger.md) | @spark-ui/components | React | 76.7 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only Select.Trigger has an icon that can show content, and has room for content in text. Not found in either: what it is for. |
| [Arrow](../rhodist-pilot-bits-ui/bits-ui-arrow.md) | bits-ui | Svelte | 66.2 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon. Only Arrow has an icon in text, room for content in text and room for content. Not found in this one: what it is for. |
| [FloatingLayerArrow](../rhodist-pilot-bits-ui/bits-ui-floatinglayerarrow.md) | bits-ui | Svelte | 61.3 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon. Only FloatingLayerArrow has an icon in text, room for content in text and room for content. Not found in this one: what it is for. |
| [MenuArrow](../rhodist-pilot-bits-ui/bits-ui-menuarrow.md) | bits-ui | Svelte | 66.3 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon. Only MenuArrow has an icon in text, room for content in text and room for content. Not found in this one: what it is for. |
