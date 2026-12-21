---
name: Combobox.Item
repository: rhodist-pilot/spark-web
source: packages/components/src/combobox/ComboboxItem.tsx
framework: React
written or installed: written
owner: none
score: 79.57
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
  - Dropdown.Item
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Combobox.Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Combobox.Item
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Combobox.Item"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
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
- **Bundle size.** The raw bundle is 56378 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7442 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, value, children, className, ref. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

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
  p0["ComboboxItemProvider"] --> c["Combobox.Item"]
  p1["ItemContent"] --> c
  c --> u0["A11yCombobox"]
  c --> u1["ComboboxWithinDialog"]
```

**Components built on Combobox.Item**

- [A11yCombobox](spark-a11ycombobox.md)
- [ComboboxWithinDialog](spark-comboboxwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Combobox.Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Combobox.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown.Item: [0.85, 0.49]
    NavigationMenuItem · bits-ui: [0.42, 0.32]
    Li · docs: [0.41, 0.10]
    Li · naive-ui: [0.41, 0.38]
    ScrollingList.Item: [0.41, 0.59]
    NzPaginationItem: [0.40, 0.47]
    Breadcrumb.Item: [0.36, 0.43]
    NavigationMenuItem · base-ui/react: [0.36, 0.51]
```

The most similar is Dropdown.Item. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dropdown.Item](spark-ui-components-dropdown-item.md) | @spark-ui/components | React | 79.1 | Both are list items. Both have a list item that can be selected, carry a label and show content, and have room for content in a list item. | Only this one can appear only sometimes. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both can appear only sometimes, have a list item that can show content, and have room for content in a list item. | Only this one has a list item that can be selected and carry a label. Only NavigationMenuItem · bits-ui has room for content. |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one can appear only sometimes, and has a list item that can be selected and carry a label. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one can appear only sometimes, and has a list item that can be selected and carry a label. |
| [ScrollingList.Item](spark-ui-components-scrollinglist-item.md) | @spark-ui/components | React | 84.9 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one can appear only sometimes, and has a list item that can be selected and carry a label. |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both can appear only sometimes, and have a list item that can carry a label and show content. | Only this one has a list item that can be selected, and has room for content in a list item. Only NzPaginationItem has a list item that can be pressed, and has a button that can carry a label and be disabled. |
| [Breadcrumb.Item](spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 75.4 | Both are list items. Both have a list item that can show content. | Only this one has a list item that can be selected and carry a label, and has room for content in a list item. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 80.3 | Both are list items. Both have a list item that can show content. | Only this one has a list item that can be selected and carry a label, and has room for content in a list item. |
