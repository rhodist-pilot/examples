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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzHref, nzTarget, nzType, nzIcon, nzDescription, nzShape, nzTrigger, nzOpen, nzPlacement, onNzOnOpenChange, onNzOpenChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 124749 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19896 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 9.5 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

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
    ComponentMeta: [0.41, 0.16]
    FloatButtonGroup: [0.41, 0.48]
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
| [ComponentMeta](ng-zorro-antd-componentmeta.md) | ng-zorro-antd | Angular | 53.8 | Both have a link that can open somewhere else and go somewhere, have a button that can be pressed, and have text that can show content. | Only this one can react to hover, and has a link that can be pressed and show content. Not found in either: what it is for. |
| [FloatButtonGroup](../rhodist-pilot-ant-design/antd-floatbuttongroup.md) | antd | React | 73.0 | Both can react to hover, and have a link that can be pressed, show content and go somewhere. | Only this one has a link that can open somewhere else. Only FloatButtonGroup has a link that can take focus and be disabled, and has a button that can be disabled. Not found in either: what it is for. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-float-button-purepanel-purepanel.md) | antd | React | 68.4 | Both can react to hover, and have a link that can be pressed, show content and go somewhere. | Only this one has a link that can open somewhere else. Only PurePanel has a link that can take focus and be disabled, and has a button that can be disabled. Not found in either: what it is for. |
