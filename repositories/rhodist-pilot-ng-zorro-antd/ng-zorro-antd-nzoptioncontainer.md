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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: notFoundContent, menuItemSelectedIcon, dropdownRender, activatedValue, listOfSelectedValue, compareWith, mode, matchWidth, itemSize, maxItemLength, isMaxMultipleCountReached, listOfContainerItem, onItemClick, onScrollToBottom. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 132.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 181.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 21.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### API Design

- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: matchWidth, itemSize, maxItemLength, isMaxMultipleCountReached. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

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
    NzEmpty: [0.31, 0.61]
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
| [NzEmpty](ng-zorro-antd-nzempty.md) | ng-zorro-antd | Angular | 73.0 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one can react to hover, appear elsewhere on the page and be pressed. Not found in either: what it is for. |
| [NzTbody](ng-zorro-antd-nztbody.md) | ng-zorro-antd | Angular | 70.0 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one can react to hover and be pressed, and has text. Only NzTbody has a row group that can show content, and has an icon in a row and an image in a row. Not found in this one: what it is for. |
| [RatingInput](../rhodist-pilot-known-components/acmeratingkit-ratinginput.md) | AcmeRatingKit | UIKit | 74.9 | Both can be pressed and appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one can react to hover and appear elsewhere on the page, and has text that can show content. Not found in either: what it is for. |
