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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzActions. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    Breadcrumb.Item: [0.42, 0.63]
    NavigationMenuItem · base-ui/react: [0.42, 0.71]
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
| [Breadcrumb.Item](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 76.3 | Both have a list item that can show content. | This one is a list and Breadcrumb.Item is a list item. Only this one can appear only sometimes, and has text in a list item and a list item in a list. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 81.4 | Both have a list item that can show content. | This one is a list and NavigationMenuItem · @base-ui/react is a list item. Only this one can appear only sometimes, and has text in a list item and a list item in a list. |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both have a list item that can show content. | This one is a list and Li · docs is a list item. Only this one can appear only sometimes, and has text in a list item and a list item in a list. Only Li · docs has room for content in a list item. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both have a list item that can show content. | This one is a list and Li · naive-ui is a list item. Only this one can appear only sometimes, and has text in a list item and a list item in a list. Only Li · naive-ui has room for content in a list item. |
