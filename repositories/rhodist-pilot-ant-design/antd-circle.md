---
name: Circle
repository: rhodist-pilot/ant-design
source: components/progress/Circle.tsx
framework: React
written or installed: written
owner: none
score: 74.5
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Circle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Circle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Circle"]{1.0000, 0.4405, 0.2143, 0.8400, 0.5000, 0.8875, 1.0000, 1.0000, 0.3182, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, children, progressStatus, strokeColor, classNames, styles, className, rootClassName, type, percent, format, status, showInfo, strokeWidth, strokeLinecap, trailColor, railColor, width, success, style, gapDegree, gapPlacement, gapPosition, size, steps, percentPosition, rounding. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 15 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 27 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: format (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 113.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 18.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 462.9 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RCCircle"] --> c["Circle"]
  p1["Tooltip"] --> c
  c --> u0["Progress"]
```

**Components built on Circle**

- [Progress](antd-components-progress-progress-progress.md)

## Similarity

```mermaid
quadrantChart
    title Circle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Circle: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarFallback: [0.57, 0.26]
    CheckboxGroupLabel: [0.57, 0.26]
    DateFieldSegment: [0.57, 0.33]
    DateRangeFieldLabel: [0.57, 0.26]
    Dropdown · rc-component/dropdown: [0.57, 0.46]
    Dropdown · antd: [0.57, 0.52]
    Dropdown.Button: [0.57, 0.44]
    EllipsisTooltip: [0.57, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarFallback](../rhodist-pilot-bits-ui/bits-ui-avatarfallback.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [CheckboxGroupLabel](../rhodist-pilot-bits-ui/bits-ui-checkboxgrouplabel.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [DateFieldSegment](../rhodist-pilot-bits-ui/bits-ui-datefieldsegment.md) | bits-ui | Svelte | 64.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [DateRangeFieldLabel](../rhodist-pilot-bits-ui/bits-ui-daterangefieldlabel.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Dropdown · @rc-component/dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) | @rc-component/dropdown | React | 71.9 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Dropdown · antd](antd-dropdown.md) | antd | React | 76.0 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Dropdown.Button](antd-dropdown-button.md) | antd | React | 70.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [EllipsisTooltip](antd-ellipsistooltip.md) | antd | React | 66.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
