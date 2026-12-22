---
name: NzCheckList
repository: rhodist-pilot/ng-zorro-antd
source: components/check-list/check-list.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 70.21
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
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

# NzCheckList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCheckList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCheckList"]{1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.8571, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzItems, nzVisible, nzIndex, nzProgress, nzTriggerRender, nzTitle, nzFooter, onNzHide. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 217421 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 33494 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-check-list-button"] --> c["NzCheckList"]
  p1["nz-check-list-content"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzCheckList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCheckList: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCheckListContent: [0.56, 0.51]
    NzTableFilter: [0.42, 0.48]
    NzThAddOn: [0.39, 0.35]
    NzTableSelection: [0.34, 0.47]
    Home: [0.32, 0.17]
    NzThSelection: [0.32, 0.34]
    NzTdAddOn: [0.31, 0.46]
    Toast: [0.22, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.0 | Both have text that can change a value and hold a value, have a heading that can show content, and have a button that can show content. | Not found in either: what it is for. |
| [NzTableFilter](ng-zorro-antd-nztablefilter.md) | ng-zorro-antd | Angular | 69.2 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one has an icon that can draw a picture. Only NzTableFilter can react to hover, has a button that can be disabled, and has text in a list item. Not found in either: what it is for. |
| [NzThAddOn](ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one has a heading, a button and text. Only NzThAddOn can react to hover, has a button that can be disabled, and has room for content in a column header. Not found in this one: what it is for. |
| [NzTableSelection](ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one has a button that can be pressed, and has an icon that can draw a picture. Only NzTableSelection can react to hover, has text that can carry a label, and has a list item in a list. Not found in either: what it is for. |
| [Home](../rhodist-pilot-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) | playground-react | React | 50.6 | Both can hold a value and change a value, and have a button that can show content and be pressed. | Only this one has a heading that can show content. Only Home can be read-only, appear elsewhere on the page and be hidden. Not found in either: what it is for. |
| [NzThSelection](ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one has a button that can be pressed, and has a heading. Only NzThSelection can react to hover, has text that can carry a label, and has room for content in a column header. Not found in this one: what it is for. |
| [NzTdAddOn](ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both can appear only sometimes, and have text that can change a value, hold a value and show content. | Only this one has a heading that can show content, and has a button that can show content and be pressed. Only NzTdAddOn has text that can carry a label, and has a button in a cell and room for content in a cell. Not found in this one: what it is for. |
| [Toast](../rhodist-pilot-spark-web/spark-ui-components-toast.md) | @spark-ui/components | React | 74.8 | Both have a heading that can show content, have a button that can show content and be pressed, and have text that can show content. | Only this one has text that can change a value and hold a value. Only Toast can carry a description, and has a button that can be hidden and react to focus. Not found in either: what it is for. |
