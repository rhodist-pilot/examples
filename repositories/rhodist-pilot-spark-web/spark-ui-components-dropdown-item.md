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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 55893 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7365 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, value, children, className, ref. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    Breadcrumb.Item: [0.37, 0.44]
    NavigationMenuItem · base-ui/react: [0.37, 0.52]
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
| [Breadcrumb.Item](spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 75.4 | Both are list items. Both have a list item that can show content. | Only this one has a list item that can be selected and carry a label, and has room for content in a list item. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 80.3 | Both are list items. Both have a list item that can show content. | Only this one has a list item that can be selected and carry a label, and has room for content in a list item. |
