---
name: NzListItem
repository: rhodist-pilot/ng-zorro-antd
source: components/list/list-item.component.ts
framework: Angular
written or installed: written
owner: "@cipchk"
score: 68.49
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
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

# NzListItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzListItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzListItem"]{1.0000, 0.9500, 0.0000, 0.4400, 0.5952, 0.9167, 1.0000, 0.0000, 0.3000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzActions, nzContent, nzExtra, nzNoFlex. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 145648 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 23619 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-list-item-extra"] --> c["NzListItem"]
```

## Similarity

```mermaid
quadrantChart
    title NzListItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzListItem: [0.93, 0.50] radius: 8, color: #1a7f37
    FileUploadPreviewGroupComponentView: [0.34, 0.77]
    SparkDotsIndicator: [0.34, 0.66]
    SparkFileUploadPreviewGroup: [0.34, 0.73]
    AccordionMountAnimationTest: [0.32, 0.56]
    AccordionMultiTest: [0.32, 0.58]
    AccordionSingleForceMountTest: [0.32, 0.56]
    AccordionSingleTest: [0.32, 0.58]
    AlertDialog: [0.32, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FileUploadPreviewGroupComponentView](../rhodist-pilot-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) | SparkDemo | SwiftUI | 84.4 | Both can appear only sometimes, and have a list. | Only this one can show content, and has room for content. Not found in either: what it is for. |
| [SparkDotsIndicator](../rhodist-pilot-spark-ios/sparkcomponentdotsindicator-sparkdotsindicator.md) | SparkComponentDotsIndicator | SwiftUI | 77.9 | Both can appear only sometimes, and have a list. | Only this one can show content, and has room for content. Not found in this one: what it is for. |
| [SparkFileUploadPreviewGroup](../rhodist-pilot-spark-ios/sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) | SparkComponentFileUpload | SwiftUI | 82.0 | Both can appear only sometimes, and have a list. | Only this one can show content, and has room for content. Not found in this one: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMultiTest: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionSingleForceMountTest: what it is for and what it is made of. |
| [AccordionSingleTest](../rhodist-pilot-bits-ui/tests-accordionsingletest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionSingleTest: what it is for and what it is made of. |
| [AlertDialog](../rhodist-pilot-bits-ui/docs-alertdialog.md) | docs | Svelte | 59.9 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AlertDialog: what it is for and what it is made of. |
