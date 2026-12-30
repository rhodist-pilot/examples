---
name: NzFloatButtonGroup
repository: rhodist-pilot/ng-zorro-antd
source: components/float-button/float-button-group.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 73.87
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzFloatButtonGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzFloatButtonGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzFloatButtonGroup"]{1.0000, 0.9833, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzHref, nzTarget, nzType, nzIcon, nzDescription, nzShape, nzTrigger, nzOpen, nzPlacement, onNzOnOpenChange, onNzOpenChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 124.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 9.5 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["nz-float-button"] --> c["NzFloatButtonGroup"]
```

## Similarity

```mermaid
quadrantChart
    title NzFloatButtonGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzFloatButtonGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    NzFloatButton: [0.58, 0.42]
    NzFloatButtonTop: [0.58, 0.29]
    NzAnchorLink: [0.49, 0.52]
    Anchor.Link: [0.42, 0.54]
    NzUploadList: [0.41, 0.48]
    ComponentMeta: [0.41, 0.17]
    FloatButtonGroup: [0.41, 0.54]
    PurePanel: [0.41, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one can react to hover. Not found in either: what it is for. |
| [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one can react to hover. Not found in either: what it is for. |
| [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one can react to hover, and has a button that can show content and be pressed. Not found in this one: what it is for. |
| [Anchor.Link](../rhodist-pilot-ant-design/antd-anchor-link.md) | antd | React | 76.5 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one can react to hover, and has a button that can show content and be pressed. Not found in this one: what it is for. |
| [NzUploadList](ng-zorro-antd-nzuploadlist.md) | ng-zorro-antd | Angular | 72.7 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one can react to hover, and has text in a button. Only NzUploadList has a link that can download a file, has text that can be pressed, and has an image that can show an image or media. Not found in either: what it is for. |
| [ComponentMeta](ng-zorro-antd-componentmeta.md) | ng-zorro-antd | Angular | 54.1 | Both have a link that can open somewhere else and go somewhere, have a button that can be pressed, and have text that can show content. | Only this one can react to hover, and has a link that can be pressed and show content. Not found in either: what it is for. |
| [FloatButtonGroup](../rhodist-pilot-ant-design/antd-floatbuttongroup.md) | antd | React | 76.0 | Both can react to hover, and have a link that can be pressed, show content and go somewhere. | Only this one has a link that can open somewhere else. Only FloatButtonGroup has a link that can take focus and be disabled, and has a button that can be disabled. Not found in either: what it is for. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-float-button-purepanel-purepanel.md) | antd | React | 68.4 | Both can react to hover, and have a link that can be pressed, show content and go somewhere. | Only this one has a link that can open somewhere else. Only PurePanel has a link that can take focus and be disabled, and has a button that can be disabled. Not found in either: what it is for. |
