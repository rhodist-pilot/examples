---
name: Dropdown.Item
repository: rhodist-pilot/spark-web
source: packages/components/src/dropdown/DropdownItem.tsx
framework: React
written or installed: written
owner: none
score: 79.07
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Combobox.Item
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Dropdown.Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown.Item
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Dropdown.Item"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 55.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled, value, children, className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["DropdownItemProvider"] --> c["Dropdown.Item"]
  p1["ItemContent"] --> c
  c --> u0["A11yDropdown"]
  c --> u1["DropdownField"]
  c --> u2["DropdownMultipleField"]
  c --> u3["DropdownWithAdjacentButtons"]
  c --> u4["DropdownWithinDialog"]
```

**Components built on Dropdown.Item**

- [A11yDropdown](spark-a11ydropdown.md)
- [DropdownField](spark-dropdownfield.md)
- [DropdownMultipleField](spark-dropdownmultiplefield.md)
- [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Dropdown.Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.Item: [0.85, 0.51]
    Li · docs: [0.42, 0.11]
    Li · naive-ui: [0.42, 0.39]
    ScrollingList.Item: [0.42, 0.60]
    NavigationMenuItem · bits-ui: [0.40, 0.33]
    NzPaginationItem: [0.38, 0.48]
    Breadcrumb.Item: [0.37, 0.45]
    NavigationMenuItem · base-ui/react: [0.37, 0.54]
```

The most similar is Combobox.Item. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox.Item](spark-ui-components-combobox-item.md) | @spark-ui/components | React | 79.6 | Both are list items. Both have a list item that can be selected, carry a label and show content, and have room for content in a list item. | Only Combobox.Item can appear only sometimes. |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one has a list item that can be selected and carry a label. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one has a list item that can be selected and carry a label. |
| [ScrollingList.Item](spark-ui-components-scrollinglist-item.md) | @spark-ui/components | React | 84.9 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one has a list item that can be selected and carry a label. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one has a list item that can be selected and carry a label. Only NavigationMenuItem · bits-ui can appear only sometimes, and has room for content. |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both have a list item that can carry a label and show content. | Only this one has a list item that can be selected, and has room for content in a list item. Only NzPaginationItem has a list item that can be pressed, and has a button that can carry a label and be disabled. |
| [Breadcrumb.Item](spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 76.3 | Both are list items. Both have a list item that can show content. | Only this one has a list item that can be selected and carry a label, and has room for content in a list item. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 81.4 | Both are list items. Both have a list item that can show content. | Only this one has a list item that can be selected and carry a label, and has room for content in a list item. |
