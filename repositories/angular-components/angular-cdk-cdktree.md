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
rhodist version: source-253f0ffe9790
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

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **File size.** The component is 1524 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 68.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
