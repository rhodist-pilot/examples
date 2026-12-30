---
name: Dropdown.Popover
repository: rhodist-pilot/spark-web
source: packages/components/src/dropdown/DropdownPopover.tsx
framework: React
written or installed: written
owner: none
score: 79.35
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - small dependency tree
  - tree shakability
  - typed inputs
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Dropdown.Popover

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown.Popover
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dropdown.Popover"]{1.0000, 0.6667, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.6667, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 53.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, matchTriggerWidth, sideOffset, className, elevation, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: children, matchTriggerWidth, sideOffset, className, elevation, ref. Add a type to each one. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: children, className, ref. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `DropdownPopover.tsx:23`: React Hook useEffect has a missing dependency: 'ctx'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkPopover.Content"] --> c["Dropdown.Popover"]
  c --> u0["A11yDropdown"]
  c --> u1["DropdownField"]
  c --> u2["DropdownMultipleField"]
  c --> u3["DropdownWithAdjacentButtons"]
  c --> u4["DropdownWithinDialog"]
```

**Components built on Dropdown.Popover**

- [A11yDropdown](spark-a11ydropdown.md)
- [DropdownField](spark-dropdownfield.md)
- [DropdownMultipleField](spark-dropdownmultiplefield.md)
- [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Dropdown.Popover
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown.Popover: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeGroup: [0.20, 0.49]
    BadgeItem: [0.20, 0.53]
    Breadcrumb · naive-ui: [0.20, 0.44]
    Breadcrumb · spark-ui/components: [0.20, 0.48]
    CheckboxGroup: [0.20, 0.53]
    ChipGroup: [0.20, 0.62]
    Dropdown.Group: [0.20, 0.51]
    MenuFilterGroup: [0.20, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [BadgeItem](spark-ui-components-badgeitem.md) | @spark-ui/components | React | 81.4 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [Breadcrumb · naive-ui](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both can carry a label and show content. | Only Breadcrumb · naive-ui has a list in a navigation. Not found in this one: what it is for. |
| [Breadcrumb · @spark-ui/components](spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 78.2 | Both can carry a label and show content. | Only Breadcrumb · @spark-ui/components has a list in a navigation. Not found in this one: what it is for. |
| [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [Dropdown.Group](spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both can carry a label and show content. | Not found in this one: what it is for. |
