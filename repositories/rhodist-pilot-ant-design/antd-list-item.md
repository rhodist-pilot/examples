---
name: List.Item
repository: rhodist-pilot/ant-design
source: components/list/Item.tsx
framework: React
written or installed: written
owner: none
score: 72.97
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# List.Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title List.Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["List.Item"]{1.0000, 0.7500, 0.2143, 0.5800, 0.5000, 0.9875, 1.0000, 0.8000, 0.0556, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, classNames, children, prefixCls, style, styles, extra, actions, colStyle. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 71.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 308.5 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: extra (slot). Rename them to match. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Col"] --> c["List.Item"]
```

## Similarity

```mermaid
quadrantChart
    title List.Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    List.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemActions: [0.62, 0.43]
    NavigationMenuItem · bits-ui: [0.52, 0.43]
    NzCronExpressionPreview: [0.44, 0.40]
    Breadcrumb.Item: [0.42, 0.56]
    NavigationMenuItem · base-ui/react: [0.42, 0.64]
    Li · docs: [0.42, 0.21]
    Li · naive-ui: [0.42, 0.49]
    ScrollingList.Item: [0.42, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzListItemActions](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both can appear only sometimes, have a list item that can show content, and have text in a list item and a list item in a list. | Only this one has room for content. Not found in this one: what it is for. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes, have a list item that can show content, and have room for content. | Only this one has text in a list item, a list item in a list and a list. Only NavigationMenuItem · bits-ui has room for content in a list item and a list item. Not found in this one: what it is for. |
| [NzCronExpressionPreview](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressionpreview.md) | ng-zorro-antd | Angular | 67.3 | Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one has room for content. Only NzCronExpressionPreview can be pressed. Not found in either: what it is for. |
| [Breadcrumb.Item](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 76.3 | Both have a list item that can show content. | Only this one can appear only sometimes, and has text in a list item and a list item in a list. Only Breadcrumb.Item has a list item. Not found in this one: what it is for. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 81.4 | Both have a list item that can show content. | Only this one can appear only sometimes, and has text in a list item and a list item in a list. Only NavigationMenuItem · @base-ui/react has a list item. Not found in this one: what it is for. |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both have a list item that can show content. | Only this one can appear only sometimes, and has text in a list item and a list item in a list. Only Li · docs has room for content in a list item and a list item. Not found in this one: what it is for. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both have a list item that can show content. | Only this one can appear only sometimes, and has text in a list item and a list item in a list. Only Li · naive-ui has room for content in a list item and a list item. Not found in this one: what it is for. |
| [ScrollingList.Item](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-item.md) | @spark-ui/components | React | 84.9 | Both have a list item that can show content. | Only this one can appear only sometimes, and has text in a list item and a list item in a list. Only ScrollingList.Item has room for content in a list item and a list item. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
