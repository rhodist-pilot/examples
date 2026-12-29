---
name: Think
repository: ant-design/x
source: es/think/Think.js
framework: React
written or installed: installed
owner: none
score: 67.31
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - keyboard operability
  - null tolerance
  - semantic elements
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Think

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Think
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Think"]{0.3333, 1.0000, 0.7662, 0.0381, 0.5000, 0.9167, 1.0000, 1.0000, 0.4667, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, style, styles, className, classNames, rootClassName, title, icon, loading, defaultExpanded, expanded, onExpand, blink, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 228.4 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot), icon (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["Think"]
  p1["LoadingOutlined"] --> c
  p2["RightOutlined"] --> c
  p3["StatusIcon"] --> c
  p4["ThinkIcon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Think
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Think: [0.93, 0.50] radius: 8, color: #1a7f37
    AccountBookFilled: [0.54, 0.56]
    AccountBookOutlined: [0.54, 0.56]
    AccountBookTwoTone: [0.54, 0.56]
    AimOutlined: [0.54, 0.56]
    AlertFilled: [0.54, 0.56]
    AlertOutlined: [0.54, 0.56]
    AlertTwoTone: [0.54, 0.56]
    AlibabaOutlined: [0.54, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only this one has room for content. Not found in this one: what it is for. |
| [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only this one has room for content. Not found in this one: what it is for. |
| [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only this one has room for content. Not found in this one: what it is for. |
| [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only this one has room for content. Not found in this one: what it is for. |
| [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only this one has room for content. Not found in this one: what it is for. |
| [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only this one has room for content. Not found in this one: what it is for. |
| [AlertTwoTone](../ant-design-ant-design-icons/ant-design-icons-alerttwotone.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only this one has room for content. Not found in this one: what it is for. |
| [AlibabaOutlined](../ant-design-ant-design-icons/ant-design-icons-alibabaoutlined.md) | @ant-design/icons | React | 70.7 | Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only this one has room for content. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
