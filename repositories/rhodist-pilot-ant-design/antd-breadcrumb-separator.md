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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_ANT\_BREADCRUMB\_SEPARATOR, children. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 56385 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 295.2 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9901 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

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
