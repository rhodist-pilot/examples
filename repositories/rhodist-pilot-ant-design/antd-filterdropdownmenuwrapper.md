---
name: FilterDropdownMenuWrapper
repository: rhodist-pilot/ant-design
source: components/table/hooks/useFilter/FilterWrapper.tsx
framework: React
written or installed: written
owner: none
score: 68.96
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FilterDropdownMenuWrapper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilterDropdownMenuWrapper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FilterDropdownMenuWrapper"]{1.0000, 1.0000, 0.8000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 34.6 KB of code from outside its repository, most of it from @rc-component/util, is-mobile. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title FilterDropdownMenuWrapper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilterDropdownMenuWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    CdkTree: [0.26, 0.82]
    ScrollingList.Items: [0.26, 0.67]
    NavigationMenuList: [0.23, 0.67]
    TableBodyCellRenderer: [0.23, 0.40]
    Accordion: [0.17, 0.55]
    Calendar: [0.17, 0.50]
    RangeCalendar: [0.17, 0.51]
    PopoverClose: [0.15, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CdkTree](../angular-components/angular-cdk-cdktree.md) | @angular/cdk | Angular | 88.0 | Both can respond to keys and show content. | Not found in this one: what it is for. |
| [ScrollingList.Items](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-items.md) | @spark-ui/components | React | 79.3 | Both can respond to keys and show content. | Only ScrollingList.Items has room for content in a list. Not found in this one: what it is for. |
| [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) | @base-ui/react | React | 79.4 | Both can respond to keys and show content. | Only NavigationMenuList can appear only sometimes. Not found in either: what it is for. |
| [TableBodyCellRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both can respond to keys and show content. | Only TableBodyCellRenderer can appear only sometimes, and has text in a cell. Not found in this one: what it is for. |
| [Accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordion.md) | @radix-ui/react-accordion | React | 72.0 | Both can respond to keys and show content. | Only Accordion can appear only sometimes. Not found in either: what it is for. |
| [Calendar](../rhodist-pilot-bits-ui/bits-ui-calendar.md) | bits-ui | Svelte | 69.0 | Both can respond to keys and show content. | Only Calendar can appear only sometimes. Not found in either: what it is for. |
| [RangeCalendar](../rhodist-pilot-bits-ui/bits-ui-rangecalendar.md) | bits-ui | Svelte | 69.5 | Both can respond to keys and show content. | Only RangeCalendar can appear only sometimes. Not found in either: what it is for. |
| [PopoverClose](../rhodist-pilot-bits-ui/bits-ui-popoverclose.md) | bits-ui | Svelte | 65.6 | Both can respond to keys and show content. | Only PopoverClose can appear only sometimes, has a button that can be pressed, and has room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
