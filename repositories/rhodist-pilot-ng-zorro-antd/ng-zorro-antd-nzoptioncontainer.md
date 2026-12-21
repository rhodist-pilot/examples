---
name: NzOptionContainer
repository: rhodist-pilot/ng-zorro-antd
source: components/select/option-container.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 66.46
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - interaction tests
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
rhodist version: source-42e1f44fabbe
---

# NzOptionContainer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzOptionContainer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzOptionContainer"]{1.0000, 0.8381, 0.0000, 0.3692, 0.5952, 0.9000, 1.0000, 0.0000, 0.7500, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: notFoundContent, menuItemSelectedIcon, dropdownRender, activatedValue, listOfSelectedValue, compareWith, mode, matchWidth, itemSize, maxItemLength, isMaxMultipleCountReached, listOfContainerItem, onItemClick, onScrollToBottom. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 132082 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 181.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 21936 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### API Design

- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: matchWidth, itemSize, maxItemLength, isMaxMultipleCountReached. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-embed-empty"] --> c["NzOptionContainer"]
  p1["nz-option-item"] --> c
  p2["nz-option-item-group"] --> c
  c --> u0["NzSelect"]
```

**Components built on NzOptionContainer**

- [NzSelect](ng-zorro-antd-nzselect.md)

## Similarity

```mermaid
quadrantChart
    title NzOptionContainer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzOptionContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzEmbedEmpty: [0.37, 0.51]
    NzListEmpty: [0.37, 0.51]
    NzList: [0.37, 0.59]
    CloseIconButton: [0.32, 0.64]
    DisplayModeToggle: [0.32, 0.82]
    NzEmpty: [0.31, 0.57]
    NzTbody: [0.31, 0.56]
    RatingInput: [0.30, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzEmbedEmpty](ng-zorro-antd-nzembedempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one can react to hover and be pressed. Not found in either: what it is for. |
| [NzListEmpty](ng-zorro-antd-nzlistempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one can react to hover and be pressed. Not found in either: what it is for. |
| [NzList](ng-zorro-antd-nzlist.md) | ng-zorro-antd | Angular | 71.6 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one can react to hover and be pressed. Not found in either: what it is for. |
| [CloseIconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both can appear elsewhere on the page and be pressed, and have an image that can show an image or media and carry a label. | Only this one can react to hover and appear only sometimes, and has text that can show content. Only CloseIconButton has an image in a button. Not found in this one: what it is for. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both can appear elsewhere on the page and be pressed, and have an image that can show an image or media and carry a label. | Only this one can react to hover and appear only sometimes, and has text that can show content. Only DisplayModeToggle has an image in a button. Not found in this one: what it is for. |
| [NzEmpty](ng-zorro-antd-nzempty.md) | ng-zorro-antd | Angular | 71.0 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one can react to hover, appear elsewhere on the page and be pressed. Not found in either: what it is for. |
| [NzTbody](ng-zorro-antd-nztbody.md) | ng-zorro-antd | Angular | 70.0 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one can react to hover and be pressed, and has text. Only NzTbody has a row group that can show content, and has an icon in a row and an image in a row. Not found in this one: what it is for. |
| [RatingInput](../rhodist-pilot-known-components/acmeratingkit-ratinginput.md) | AcmeRatingKit | UIKit | 74.9 | Both can be pressed and appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one can react to hover and appear elsewhere on the page, and has text that can show content. Not found in either: what it is for. |
