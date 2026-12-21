---
name: NzListItemActions
repository: rhodist-pilot/ng-zorro-antd
source: components/list/list-item-cell.ts
framework: Angular
written or installed: written
owner: "@cipchk"
score: 68.78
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
  - loading state handling
  - pluralization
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

# NzListItemActions

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzListItemActions
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzListItemActions"]{1.0000, 1.0000, 0.0000, 0.4400, 0.5952, 0.9167, 1.0000, 0.0000, 0.4000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzActions. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzListItemActions
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzListItemActions: [0.93, 0.50] radius: 8, color: #1a7f37
    List.Item: [0.62, 0.57]
    NavigationMenuItem · bits-ui: [0.51, 0.50]
    NzPaginationDefault: [0.48, 0.47]
    NzCronExpressionPreview: [0.45, 0.47]
    Breadcrumb.Item: [0.42, 0.61]
    NavigationMenuItem · base-ui/react: [0.42, 0.69]
    Li · docs: [0.42, 0.28]
    Li · naive-ui: [0.42, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [List.Item](../rhodist-pilot-ant-design/antd-list-item.md) | antd | React | 73.0 | Both can appear only sometimes, have a list item that can show content, and have text in a list item and a list item in a list. | Only List.Item has room for content. Not found in List.Item: what it is for. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes, and have a list item that can show content. | This one is a list and NavigationMenuItem · bits-ui is a list item. Only this one has text in a list item and a list item in a list. Only NavigationMenuItem · bits-ui has room for content in a list item and room for content. |
| [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both are lists. Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one has text in a list item. Only NzPaginationDefault has a list item that can be disabled. |
| [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) | ng-zorro-antd | Angular | 67.3 | Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only NzCronExpressionPreview can be pressed. Not found in NzCronExpressionPreview: what it is for. |
| [Breadcrumb.Item](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 75.4 | Both have a list item that can show content. | This one is a list and Breadcrumb.Item is a list item. Only this one can appear only sometimes, and has text in a list item and a list item in a list. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 80.3 | Both have a list item that can show content. | This one is a list and NavigationMenuItem · @base-ui/react is a list item. Only this one can appear only sometimes, and has text in a list item and a list item in a list. |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both have a list item that can show content. | This one is a list and Li · docs is a list item. Only this one can appear only sometimes, and has text in a list item and a list item in a list. Only Li · docs has room for content in a list item. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both have a list item that can show content. | This one is a list and Li · naive-ui is a list item. Only this one can appear only sometimes, and has text in a list item and a list item in a list. Only Li · naive-ui has room for content in a list item. |
