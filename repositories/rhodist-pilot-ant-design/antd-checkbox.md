---
name: Checkbox
repository: rhodist-pilot/ant-design
source: components/checkbox/Checkbox.tsx
framework: React
written or installed: written
owner: none
score: 80.03
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - simple functions
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Checkbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Checkbox"]{0.6667, 1.0000, 0.7500, 0.6875, 0.8769, 0.5000, 0.8875, 1.0000, 1.0000, 0.1071, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 25 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 85.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 425.6 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 14.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, rootClassName, onClick, onMouseEnter, onMouseLeave, onKeyPress, onKeyDown, tabIndex, children, id, autoFocus, type, skipGroup, required. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input count.** The component takes 28 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Checkbox.tsx:169`: React Hook useEffect has a missing dependency: 'checkboxGroup'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RcCheckbox"] --> c["Checkbox"]
  p1["Wave"] --> c
  c --> u0["Group"]
  c --> u1["ListItem"]
  c --> u2["Transfer.List"]
```

**Components built on Checkbox**

- [Group](antd-components-checkbox-group-group.md)
- [ListItem](antd-components-transfer-listitem-listitem.md)
- [Transfer.List](antd-transfer-list.md)

## Similarity

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Checkbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Group: [0.59, 0.42]
    Transfer.List: [0.59, 0.41]
    ContextMenuTrigger: [0.58, 0.43]
    Cell: [0.56, 0.24]
    Ellipsis: [0.56, 0.14]
    NPerformantEllipsis: [0.56, 0.33]
    Radio: [0.50, 0.51]
    RadioButton: [0.50, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Group](antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Group has room for content. Not found in either: what it is for. |
| [Transfer.List](antd-transfer-list.md) | antd | React | 74.9 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Transfer.List has room for content. Not found in either: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has room for content in text. Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Cell can appear elsewhere on the page, and has room for content. Not found in this one: what it is for. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Ellipsis can appear elsewhere on the page, and has room for content. Not found in this one: what it is for. |
| [NPerformantEllipsis](../rhodist-pilot-naive-ui/naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only NPerformantEllipsis can appear elsewhere on the page, and has room for content. Not found in this one: what it is for. |
| [Radio](antd-radio.md) | antd | React | 80.8 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Radio has text that can carry a label. Not found in either: what it is for. |
| [RadioButton](antd-radiobutton.md) | antd | React | 76.6 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only RadioButton has text that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
