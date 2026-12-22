---
name: NzTableInnerScroll
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/table/table-inner-scroll.component.ts
framework: Angular
written or installed: written
owner: none
score: 65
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
  - loading state handling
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

# NzTableInnerScroll

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTableInnerScroll
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTableInnerScroll"]{1.0000, 0.7306, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.0000, 0.3765, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: data, scrollX, scrollY, contentTemplate, widthConfig, listOfColWidth, theadTemplate, tfootTemplate, tfootFixed, virtualTemplate, virtualItemSize, virtualMaxBufferPx, virtualMinBufferPx, tableMainElement, virtualForTrackBy, verticalScrollBarWidth, noDataVirtualHeight. _Effort: small._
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
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 143404 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 23210 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 64.4 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: virtualItemSize, virtualMaxBufferPx, virtualMinBufferPx, verticalScrollBarWidth, noDataVirtualHeight. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzTableInnerScroll"] --> u0["NzTable"]
```

**Components built on NzTableInnerScroll**

- [NzTable](ng-zorro-antd-nztable.md)

## Similarity

```mermaid
quadrantChart
    title NzTableInnerScroll
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTableInnerScroll: [0.93, 0.50] radius: 8, color: #1a7f37
    Header: [0.37, 0.57]
    CdkTable: [0.33, 0.87]
    CalendarGridBody: [0.32, 0.42]
    CalendarGridHead: [0.32, 0.42]
    NzTfootSummary: [0.32, 0.68]
    NzTableContent: [0.31, 0.58]
    ListyWithForwardRef: [0.29, 0.52]
    RawListWithRef: [0.29, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Header](../rhodist-pilot-naive-ui/naive-ui-header.md) | naive-ui | Vue | 69.3 | Both can scroll and appear only sometimes, and have a row group in a table and a table. | Only Header has a row in a row group. Not found in this one: what it is for. |
| [CdkTable](../angular-components/angular-cdk-cdktable.md) | @angular/cdk | Angular | 87.1 | Both can appear only sometimes, and have a row group that can show content. | Only this one can scroll, and has a row group in a table and a table. Not found in either: what it is for. |
| [CalendarGridBody](../rhodist-pilot-bits-ui/bits-ui-calendargridbody.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, and have a row group that can show content. | Only this one can scroll, and has a row group in a table and a table. Only CalendarGridBody has room for content in a row group. Not found in this one: what it is for. |
| [CalendarGridHead](../rhodist-pilot-bits-ui/bits-ui-calendargridhead.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, and have a row group that can show content. | Only this one can scroll, and has a row group in a table and a table. Only CalendarGridHead has room for content in a row group. Not found in this one: what it is for. |
| [NzTfootSummary](ng-zorro-antd-nztfootsummary.md) | ng-zorro-antd | Angular | 76.0 | Both can appear only sometimes, and have a row group that can show content. | Only this one can scroll, and has a row group in a table and a table. Only NzTfootSummary has room for content in a row group. Not found in this one: what it is for. |
| [NzTableContent](ng-zorro-antd-nztablecontent.md) | ng-zorro-antd | Angular | 69.7 | Both can appear only sometimes, have a row group that can show content, and have a row group in a table and a table. | Only this one can scroll. Only NzTableContent has a table that can show content, and has room for content in a table. Not found in this one: what it is for. |
| [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) | @rc-component/listy | React | 66.4 | Both can scroll, appear only sometimes and show content. | Only this one has a row group in a table. Not found in either: what it is for. |
| [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) | @rc-component/listy | React | 70.5 | Both can scroll, appear only sometimes and show content. | Only this one has a row group in a table. Not found in either: what it is for. |
