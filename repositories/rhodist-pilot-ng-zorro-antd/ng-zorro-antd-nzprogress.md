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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzShowInfo, nzWidth, nzStrokeColor, nzSize, nzFormat, nzSuccessPercent, nzPercent, nzStrokeWidth, nzGapDegree, nzStatus, nzType, nzGapPosition, nzStrokeLinecap, nzSteps. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 51.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 9.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 25 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 338 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzWidth. Add a type to each one. _Effort: medium._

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
