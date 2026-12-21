---
name: Popover
repository: rhodist-pilot/ant-design
source: components/popover/index.tsx
framework: React
written or installed: written
owner: none
score: 79.15
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Popover

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Popover
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Popover"]{1.0000, 0.6777, 0.5970, 0.6769, 0.5000, 0.9625, 1.0000, 1.0000, 0.2414, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 22 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 120653 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 447.3 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 18511 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, content, onOpenChange, classNames, styles, style, className, rootClassName, color, placement, builtinPlacements, openClassName, arrow, autoAdjustOverflow, getPopupContainer, children, destroyOnHidden, destroyTooltipOnHide, overlayStyle, overlayInnerStyle, overlayClassName, motion, open, defaultOpen, afterOpenChange, prefixCls, trigger, mouseEnterDelay, mouseLeaveDelay. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input count.** The component takes 29 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: afterOpenChange (event). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Tooltip"] --> c["Popover"]
  c --> u0["Avatar.Group"]
  c --> u1["ColorPicker"]
  c --> u2["Popconfirm"]
  c --> u3["Sources"]
```

**Components built on Popover**

- [Avatar.Group](antd-avatar-group.md)
- [ColorPicker](antd-colorpicker.md)
- [Popconfirm](antd-popconfirm.md)
- [Sources](../ant-design-x/ant-design-x-sources.md)

## Similarity

```mermaid
quadrantChart
    title Popover
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Popover: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarFallback: [0.57, 0.18]
    CheckboxGroupLabel: [0.57, 0.18]
    Circle: [0.57, 0.42]
    DateFieldSegment: [0.57, 0.25]
    DateRangeFieldLabel: [0.57, 0.18]
    Dropdown · rc-component/dropdown: [0.57, 0.38]
    Dropdown · antd: [0.57, 0.45]
    Dropdown.Button: [0.57, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarFallback](../rhodist-pilot-bits-ui/bits-ui-avatarfallback.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [CheckboxGroupLabel](../rhodist-pilot-bits-ui/bits-ui-checkboxgrouplabel.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Circle](antd-circle.md) | antd | React | 74.5 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [DateFieldSegment](../rhodist-pilot-bits-ui/bits-ui-datefieldsegment.md) | bits-ui | Svelte | 64.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [DateRangeFieldLabel](../rhodist-pilot-bits-ui/bits-ui-daterangefieldlabel.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Dropdown · @rc-component/dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) | @rc-component/dropdown | React | 71.9 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Dropdown · antd](antd-dropdown.md) | antd | React | 76.0 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Dropdown.Button](antd-dropdown-button.md) | antd | React | 70.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
