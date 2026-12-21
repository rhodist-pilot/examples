---
name: Popover.Content
repository: rhodist-pilot/spark-web
source: packages/components/src/popover/PopoverContent.tsx
framework: React
written or installed: written
owner: none
score: 83.48
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Popover.Content

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Popover.Content
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Popover.Content"]{1.0000, 1.0000, 0.8417, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.7059, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 211.5 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className, children, matchTriggerWidth, align, arrowPadding, asChild, avoidCollisions, aria-labelledby, collisionBoundary, collisionPadding, hideWhenDetached, side, sideOffset, sticky, inset, elevation. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RadixPopover.Content"] --> c["Popover.Content"]
  c --> u0["A11yPopover"]
  c --> u1["Combobox.Popover"]
  c --> u2["Dropdown.Popover"]
```

**Components built on Popover.Content**

- [A11yPopover](spark-a11ypopover.md)
- [Combobox.Popover](spark-ui-components-combobox-popover.md)
- [Dropdown.Popover](spark-ui-components-dropdown-popover.md)

## Similarity

```mermaid
quadrantChart
    title Popover.Content
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Popover.Content: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeGroup: [0.20, 0.42]
    BadgeItem: [0.20, 0.41]
    Breadcrumb · naive-ui: [0.20, 0.37]
    Breadcrumb · spark-ui/components: [0.20, 0.40]
    CheckboxGroup: [0.20, 0.43]
    ChipGroup: [0.20, 0.55]
    Dropdown.Group: [0.20, 0.44]
    MenuFilterGroup: [0.20, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [BadgeItem](spark-ui-components-badgeitem.md) | @spark-ui/components | React | 78.0 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [Breadcrumb · naive-ui](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both can carry a label and show content. | Only Breadcrumb · naive-ui has a list in a navigation. Not found in this one: what it is for. |
| [Breadcrumb · @spark-ui/components](spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 77.4 | Both can carry a label and show content. | Only Breadcrumb · @spark-ui/components has a list in a navigation. Not found in this one: what it is for. |
| [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 79.5 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [Dropdown.Group](spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both can carry a label and show content. | Not found in this one: what it is for. |
