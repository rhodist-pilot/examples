---
name: CdkTree
repository: angular/components
source: fesm2022/tree.mjs
framework: Angular
written or installed: installed
owner: none
score: 87.96
findings:
  - composed content
  - error containment
  - import hygiene
  - input defaults
  - loading state handling
  - null tolerance
  - small files
very similar components: none
component version: 22.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CdkTree

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CdkTree
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CdkTree"]{1.0000, 1.0000, 0.8000, 1.0000, 1.0000, 0.7500, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **File size.** The component is 1524 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 68559 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10548 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CdkTree
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CdkTree: [0.93, 0.50] radius: 8, color: #1a7f37
    NodeList: [0.30, 0.20]
    Tree: [0.30, 0.03]
    WaTree: [0.29, 0.23]
    FilterDropdownMenuWrapper: [0.26, 0.18]
    Accordion: [0.23, 0.23]
    Calendar: [0.23, 0.18]
    RangeCalendar: [0.23, 0.19]
    FocusScope: [0.18, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NodeList](../react-component-tree/rc-component-tree-nodelist.md) | @rc-component/tree | React | 70.2 | Both are trees. Both can show content, and have a tree. | Only this one has a tree that can show content and respond to keys. Only NodeList can be hidden and appear only sometimes. |
| [Tree](../react-component-tree/rc-component-tree-tree.md) | @rc-component/tree | React | 59.6 | Both are trees. Both can show content, and have a tree. | Only this one has a tree that can show content and respond to keys. Only Tree can be hidden and appear only sometimes. |
| [WaTree](../rhodist-pilot-webawesome/awesome-me-webawesome-watree.md) | @awesome.me/webawesome | Lit | 71.7 | Both are trees. Both can respond to keys and show content, and have a tree. | Only WaTree has a tree that can react to focus, take focus and take several choices. |
| [FilterDropdownMenuWrapper](../rhodist-pilot-ant-design/antd-filterdropdownmenuwrapper.md) | antd | React | 69.0 | Both can respond to keys and show content. | Not found in FilterDropdownMenuWrapper: what it is for. |
| [Accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordion.md) | @radix-ui/react-accordion | React | 72.0 | Both can respond to keys and show content. | Only Accordion can appear only sometimes. Not found in Accordion: what it is for. |
| [Calendar](../rhodist-pilot-bits-ui/bits-ui-calendar.md) | bits-ui | Svelte | 69.0 | Both can respond to keys and show content. | Only Calendar can appear only sometimes, and has room for content. Not found in Calendar: what it is for. |
| [RangeCalendar](../rhodist-pilot-bits-ui/bits-ui-rangecalendar.md) | bits-ui | Svelte | 69.5 | Both can respond to keys and show content. | Only RangeCalendar can appear only sometimes, and has room for content. Not found in RangeCalendar: what it is for. |
| [FocusScope](../rhodist-pilot-primitives/radix-ui-react-focus-scope-focusscope.md) | @radix-ui/react-focus-scope | React | 73.7 | Both can respond to keys and show content. | Only FocusScope can take focus. Not found in FocusScope: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
