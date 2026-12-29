---
name: Dropdown
repository: rhodist-pilot/ant-design
source: components/dropdown/dropdown.tsx
framework: React
written or installed: written
owner: none
score: 75.96
findings:
  - accessibility tests
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - small files
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Dropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dropdown"]{1.0000, 0.6458, 0.7143, 0.6462, 0.5000, 0.6906, 1.0000, 0.8000, 0.1965, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 17 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 205.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 29.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 561.2 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @rc-component/menu. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 28 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: dropdownRender (slot), popupRender (slot). Rename them to match. _Effort: large._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 349 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: autoFocus, align, prefixCls, className, rootClassName, transitionName, forceRender, mouseEnterDelay, mouseLeaveDelay, openClassName, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RcDropdown"] --> c["Dropdown"]
  c --> u0["Dropdown.Button"]
  c --> u1["FilterDropdown"]
  c --> u2["InternalBreadcrumbItem"]
  c --> u3["ThemeEditor"]
  c --> u4["Transfer.List"]
```

**Components built on Dropdown**

- [Dropdown.Button](antd-dropdown-button.md)
- [FilterDropdown](antd-filterdropdown.md)
- [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md)
- [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md)
- [Transfer.List](antd-transfer-list.md)

## Similarity

```mermaid
quadrantChart
    title Dropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarFallback: [0.57, 0.24]
    CheckboxGroupLabel: [0.57, 0.24]
    Circle: [0.57, 0.48]
    DateFieldSegment: [0.57, 0.30]
    DateRangeFieldLabel: [0.57, 0.24]
    Dropdown · rc-component/dropdown: [0.57, 0.43]
    Dropdown.Button: [0.57, 0.41]
    EllipsisTooltip: [0.57, 0.35]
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
| [Dropdown.Button](antd-dropdown-button.md) | antd | React | 70.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [EllipsisTooltip](antd-ellipsistooltip.md) | antd | React | 66.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
