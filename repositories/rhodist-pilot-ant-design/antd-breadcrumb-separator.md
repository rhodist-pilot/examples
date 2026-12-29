---
name: Breadcrumb.Separator
repository: rhodist-pilot/ant-design
source: components/breadcrumb/BreadcrumbSeparator.tsx
framework: React
written or installed: written
owner: none
score: 80.41
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Breadcrumb.Separator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Breadcrumb.Separator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Breadcrumb.Separator"]{1.0000, 1.0000, 0.8000, 0.2143, 0.5400, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_ANT\_BREADCRUMB\_SEPARATOR, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 56.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 295.2 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 9.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Breadcrumb.Separator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Breadcrumb.Separator: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb.Item: [0.23, 0.43]
    Li · docs: [0.23, 0.08]
    Li · naive-ui: [0.23, 0.37]
    NavigationMenuItem · base-ui/react: [0.23, 0.52]
    ScrollingList.Item: [0.23, 0.57]
    List.Item: [0.21, 0.38]
    NavigationMenuItem · bits-ui: [0.21, 0.31]
    NzListItemActions: [0.21, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb.Item](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 76.3 | Both have a list item that can show content. | Only this one has a list item that can be hidden. Not found in this one: what it is for and what it is made of. |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both have a list item that can show content. | Only this one has a list item that can be hidden. Not found in this one: what it is for and what it is made of. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both have a list item that can show content. | Only this one has a list item that can be hidden. Not found in this one: what it is for and what it is made of. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 81.4 | Both have a list item that can show content. | Only this one has a list item that can be hidden. Not found in this one: what it is for and what it is made of. |
| [ScrollingList.Item](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-item.md) | @spark-ui/components | React | 84.9 | Both have a list item that can show content. | Only this one has a list item that can be hidden. Not found in this one: what it is for and what it is made of. |
| [List.Item](antd-list-item.md) | antd | React | 73.0 | Both have a list item that can show content. | Only this one has a list item that can be hidden. Only List.Item can appear only sometimes. Not found in this one: what it is for and what it is made of. Not found in List.Item: what it is for. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both have a list item that can show content. | Only this one has a list item that can be hidden. Only NavigationMenuItem · bits-ui can appear only sometimes. Not found in this one: what it is for and what it is made of. |
| [NzListItemActions](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both have a list item that can show content. | Only this one has a list item that can be hidden. Only NzListItemActions can appear only sometimes. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
