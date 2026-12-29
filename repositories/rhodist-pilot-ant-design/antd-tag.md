---
name: Tag
repository: rhodist-pilot/ant-design
source: components/tag/index.tsx
framework: React
written or installed: written
owner: none
score: 79.2
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - keyboard operability
  - null tolerance
  - simple functions
  - validated urls
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Tag

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Tag"]{0.7500, 1.0000, 0.7000, 0.7390, 0.8000, 0.5000, 0.7625, 1.0000, 1.0000, 0.1765, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 14 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 103.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 455.3 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 17.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: closeIcon (slot), icon (slot). Rename them to match. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, rootClassName, style, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 29 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["PresetCmp"] --> c["Tag"]
  p1["StatusCmp"] --> c
  p2["Wave"] --> c
  c --> u0["ThemeEditor"]
```

**Components built on Tag**

- [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md)

## Similarity

```mermaid
quadrantChart
    title Tag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tag: [0.93, 0.50] radius: 8, color: #1a7f37
    SortButton: [0.41, 0.18]
    Cell: [0.38, 0.25]
    Ellipsis: [0.38, 0.16]
    NPerformantEllipsis: [0.38, 0.35]
    TreeNodeSwitcher: [0.37, 0.29]
    Checkbox: [0.35, 0.53]
    Code: [0.35, 0.31]
    Dropdown.Value: [0.35, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SortButton](../rhodist-pilot-naive-ui/naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both are text. Both can appear only sometimes, and have text that can be disabled, be pressed and show content. | Only this one has text that can go somewhere and open somewhere else, and has room for content in text. Only SortButton has text that can carry a label and be hidden, and has an icon in text. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both are text. Both can appear only sometimes, and have text that can be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only Cell can appear elsewhere on the page, has text that can react to hover, and has room for content. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both are text. Both can appear only sometimes, and have text that can be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only Ellipsis can appear elsewhere on the page, has text that can react to hover, and has room for content. |
| [NPerformantEllipsis](../rhodist-pilot-naive-ui/naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both are text. Both can appear only sometimes, and have text that can be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only NPerformantEllipsis can appear elsewhere on the page, has text that can react to hover, and has room for content. |
| [TreeNodeSwitcher](../rhodist-pilot-naive-ui/naive-ui-treenodeswitcher.md) | naive-ui | Vue | 66.5 | Both are text. Both can appear only sometimes, and have text that can be disabled, be pressed and show content. | Only this one has text that can go somewhere and open somewhere else, and has room for content in text. Only TreeNodeSwitcher has text that can carry a label and be hidden, and has an image that can carry a label. |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can go somewhere, open somewhere else and be disabled. |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can go somewhere, open somewhere else and be disabled. |
| [Dropdown.Value](../rhodist-pilot-spark-web/spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can go somewhere, open somewhere else and be disabled. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
