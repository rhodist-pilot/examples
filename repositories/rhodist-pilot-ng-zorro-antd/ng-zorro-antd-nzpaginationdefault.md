---
name: NzPaginationDefault
repository: rhodist-pilot/ng-zorro-antd
source: components/pagination/pagination-default.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 67.03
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

# NzPaginationDefault

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzPaginationDefault
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzPaginationDefault"]{1.0000, 0.7795, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.0000, 0.4584, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzSize, itemRender, showTotal, disabled, locale, showSizeChanger, showQuickJumper, total, pageIndex, pageSize, pageSizeOptions, onPageIndexChange, onPageSizeChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 255729 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 38279 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: disabled, showSizeChanger, showQuickJumper, total, pageIndex, pageSize. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzPaginationDefault"] --> u0["NzPagination"]
```

**Components built on NzPaginationDefault**

- [NzPagination](ng-zorro-antd-nzpagination.md)

## Similarity

```mermaid
quadrantChart
    title NzPaginationDefault
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzPaginationDefault: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemActions: [0.48, 0.53]
    ProgressTrackerVerticalView: [0.45, 0.58]
    NzPaginationSimple: [0.41, 0.58]
    Paragraph: [0.34, 0.58]
    List.Item: [0.32, 0.60]
    NzTimeline: [0.31, 0.53]
    NzTabNavOperation: [0.31, 0.63]
    NzCronExpressionPreview: [0.30, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both are lists. Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one has a list item that can be disabled. Only NzListItemActions has text in a list item. |
| [ProgressTrackerVerticalView](../rhodist-pilot-spark-ios/sparkcomponentprogresstracker-progresstrackerverticalview.md) | SparkComponentProgressTracker | SwiftUI | 72.0 | Both are lists. Both can be disabled and appear only sometimes, and have a list. | Only this one has a list item that can show content. Only ProgressTrackerVerticalView has text. |
| [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) | ng-zorro-antd | Angular | 71.6 | Both are lists. Both can appear only sometimes, have a list item that can be disabled and show content, and have a list item in a list. | Only NzPaginationSimple has a list item that can carry a label and be pressed, and has a text field that can respond to keys. |
| [Paragraph](../rhodist-pilot-ant-design/antd-paragraph.md) | antd | React | 71.7 | Both are lists. Both can appear only sometimes, and have a list item in a list and a list. | Only this one has a list item that can be disabled and show content. |
| [List.Item](../rhodist-pilot-ant-design/antd-list-item.md) | antd | React | 73.0 | Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one has a list item that can be disabled. Only List.Item has text in a list item and room for content. Not found in List.Item: what it is for. |
| [NzTimeline](ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both are lists. Both can appear only sometimes and show content, and have a list item in a list and a list. | Only this one has a list item that can be disabled and show content. Only NzTimeline has a list that can show content, and has room for content. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both are lists. Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one has a list item that can be disabled. Only NzTabNavOperation has a button that can be hidden and react to hover, and has a list item that can be pressed. |
| [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) | ng-zorro-antd | Angular | 67.3 | Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one has a list item that can be disabled. Only NzCronExpressionPreview can be pressed. Not found in NzCronExpressionPreview: what it is for. |
