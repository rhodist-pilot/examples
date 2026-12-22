---
name: NzTableSelection
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/addon/selection.component.ts
framework: Angular
written or installed: written
owner: none
score: 68.26
findings:
  - changelog
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - pluralization
  - state coverage
  - test existence
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzTableSelection

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTableSelection
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTableSelection"]{1.0000, 1.0000, 0.7500, 0.0000, 0.0000, 0.5952, 0.9167, 1.0000, 0.8000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: listOfSelections, checked, disabled, indeterminate, label, showCheckbox, showRowSelection, onCheckedChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 143107 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 21167 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: checked, disabled, indeterminate, showCheckbox, showRowSelection. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-dropdown-menu"] --> c["NzTableSelection"]
  c --> u0["NzThSelection"]
```

**Components built on NzTableSelection**

- [NzThSelection](ng-zorro-antd-nzthselection.md)

## Similarity

```mermaid
quadrantChart
    title NzTableSelection
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTableSelection: [0.93, 0.50] radius: 8, color: #1a7f37
    NzThSelection: [0.59, 0.38]
    NzTableFilter: [0.45, 0.51]
    NzThAddOn: [0.36, 0.38]
    NzTdAddOn: [0.36, 0.50]
    NzCheckList: [0.34, 0.53]
    NzCheckListContent: [0.34, 0.55]
    NzTabNavOperation: [0.27, 0.61]
    NzCarousel: [0.25, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzThSelection](ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both have text that can change a value and hold a value, and have a list item that can be pressed and show content. | Only this one has text. Only NzThSelection has room for content in a column header and text in a column header. Not found in this one: what it is for. |
| [NzTableFilter](ng-zorro-antd-nztablefilter.md) | ng-zorro-antd | Angular | 69.2 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has text that can carry a label. Only NzTableFilter has a button that can be disabled and be pressed, and has text in a list item. Not found in either: what it is for. |
| [NzThAddOn](ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has text that can carry a label. Only NzThAddOn has a column header that can be pressed, and has a button that can be disabled and be pressed. Not found in this one: what it is for. |
| [NzTdAddOn](ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both can appear only sometimes, and have text that can change a value, hold a value and carry a label. | Only this one can react to hover, and has a list item that can be pressed and show content. Only NzTdAddOn has a button in a cell, room for content in a cell and text in a cell. Not found in this one: what it is for. |
| [NzCheckList](ng-zorro-antd-nzchecklist.md) | ng-zorro-antd | Angular | 70.2 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one can react to hover, has text that can carry a label, and has a list item in a list. Only NzCheckList has a button that can be pressed, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.0 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one can react to hover, has text that can carry a label, and has a list item in a list. Only NzCheckListContent has a button that can be pressed, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both can react to hover, have a list item that can be pressed and show content, and have a list item in a list. | Only this one has text that can change a value, hold a value and carry a label. Only NzTabNavOperation has a button that can be hidden, take focus and be pressed. Not found in this one: what it is for. |
| [NzCarousel](ng-zorro-antd-nzcarousel.md) | ng-zorro-antd | Angular | 73.2 | Both can carry a label, have a list item that can be pressed and show content, and have a list item in a list. | Only this one has text that can change a value, hold a value and carry a label. Only NzCarousel can take focus, and has a button that can carry a label and be pressed. Not found in either: what it is for. |
