---
name: Dropdown.Items
repository: rhodist-pilot/spark-web
source: packages/components/src/dropdown/DropdownItems.tsx
framework: React
written or installed: written
owner: none
score: 76.66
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
  - Ol · docs
  - Ol · naive-ui
  - Ul · docs
  - Ul · naive-ui
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Dropdown.Items

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown.Items
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dropdown.Items"]{1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 53606 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6998 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. _Effort: small._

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
  c["Dropdown.Items"] --> u0["A11yDropdown"]
  c --> u1["DropdownField"]
  c --> u2["DropdownMultipleField"]
  c --> u3["DropdownWithAdjacentButtons"]
  c --> u4["DropdownWithinDialog"]
```

**Components built on Dropdown.Items**

- [A11yDropdown](spark-a11ydropdown.md)
- [DropdownField](spark-dropdownfield.md)
- [DropdownMultipleField](spark-dropdownmultiplefield.md)
- [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Dropdown.Items
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown.Items: [0.93, 0.50] radius: 8, color: #1a7f37
    Ol · docs: [0.77, 0.15]
    Ol · naive-ui: [0.77, 0.44]
    Ul · docs: [0.77, 0.15]
    Ul · naive-ui: [0.77, 0.44]
    Legend: [0.71, 0.45]
    List: [0.70, 0.41]
    NavigationMenuList: [0.68, 0.29]
    NzTimeline: [0.61, 0.37]
```

The most similar is Ol · docs. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Ol · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Ul · docs](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Ul · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ul.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content, and have room for content in a list. | — |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both are lists. Both have a list that can show content. | Only this one has room for content in a list. |
| [List](../rhodist-pilot-naive-ui/naive-ui-list.md) | naive-ui | Vue | 71.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only List can appear only sometimes. |
| [NavigationMenuList](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only NavigationMenuList can appear only sometimes, and has room for content. |
| [NzTimeline](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both are lists. Both have a list that can show content. | Only this one has room for content in a list. Only NzTimeline can appear only sometimes, and has a list item in a list and room for content. |
