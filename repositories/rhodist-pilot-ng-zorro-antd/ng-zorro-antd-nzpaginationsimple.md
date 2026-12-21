---
name: NzPaginationSimple
repository: rhodist-pilot/ng-zorro-antd
source: components/pagination/pagination-simple.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 71.62
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - form field name
  - form integration
  - import hygiene
  - input documentation
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - NzPagination
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzPaginationSimple

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzPaginationSimple
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzPaginationSimple"]{0.6923, 1.0000, 0.8095, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.5000, 1.0000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: itemRender, disabled, locale, total, pageIndex, pageSize, onPageIndexChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 41395 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: disabled, total, pageIndex, pageSize. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzPaginationSimple"] --> u0["NzPagination"]
```

**Components built on NzPaginationSimple**

- [NzPagination](ng-zorro-antd-nzpagination.md)

## Similarity

```mermaid
quadrantChart
    title NzPaginationSimple
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzPaginationSimple: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPagination: [0.75, 0.40]
    NzTable: [0.57, 0.37]
    NzPaginationDefault: [0.41, 0.42]
    NzListItemActions: [0.33, 0.45]
    ListBody: [0.33, 0.57]
    NzTabNavOperation: [0.31, 0.55]
    ProgressTrackerVerticalView: [0.29, 0.51]
    NzPaginationItem: [0.29, 0.60]
```

The most similar is NzPagination. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPagination](ng-zorro-antd-nzpagination.md) | ng-zorro-antd | Angular | 65.6 | Both have a list item that can be disabled, carry a label and be pressed, and have a text field that can respond to keys. | Not found in NzPagination: what it is for. |
| [NzTable](ng-zorro-antd-nztable.md) | ng-zorro-antd | Angular | 63.5 | Both have a list item that can be disabled, carry a label and be pressed, and have a text field that can respond to keys. | Only NzTable can scroll, has a row group that can show content, and has a row group in a table. Not found in NzTable: what it is for. |
| [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both are lists. Both can appear only sometimes, have a list item that can be disabled and show content, and have a list item in a list. | Only this one has a list item that can carry a label and be pressed, and has a text field that can respond to keys. |
| [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both are lists. Both can appear only sometimes, have a list item that can show content, and have text in a list item and a list item in a list. | Only this one has a list item that can be disabled, carry a label and be pressed. |
| [ListBody](../rhodist-pilot-ant-design/antd-listbody.md) | antd | React | 75.5 | Both are lists. Both can be disabled and be pressed, have a list item that can carry a label, and have text in a list item. | Only this one has a list item that can be disabled and be pressed, and has a text field that can respond to keys. Only ListBody has a list that can scroll, has text that can react to hover, and has a button that can carry a label. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both are lists. Both can appear only sometimes, have a list item that can be pressed and show content, and have a list item in a list. | Only this one has a list item that can be disabled and carry a label, and has a text field that can respond to keys. Only NzTabNavOperation has a button that can be hidden, react to hover and take focus. |
| [ProgressTrackerVerticalView](../rhodist-pilot-spark-ios/sparkcomponentprogresstracker-progresstrackerverticalview.md) | SparkComponentProgressTracker | SwiftUI | 72.0 | Both are lists. Both can be disabled and appear only sometimes, and have a list and text. | Only this one has a list item that can carry a label and be pressed, and has a text field that can respond to keys. |
| [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both can be disabled, and have a list item that can carry a label, be pressed and show content. | This one is a list and NzPaginationItem is a list item. Only this one has a list item that can be disabled, and has a text field that can respond to keys and be disabled. Only NzPaginationItem has a button that can carry a label and be disabled, and has a button in a list item. |
