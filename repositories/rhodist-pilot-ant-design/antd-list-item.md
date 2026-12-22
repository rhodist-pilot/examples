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
rhodist version: source-28849daf2d67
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

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, classNames, children, prefixCls, style, styles, extra, actions, colStyle. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 71482 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 308.5 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12307 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: extra (slot). _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
