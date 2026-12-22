---
name: Combobox.Items
repository: rhodist-pilot/spark-web
source: packages/components/src/combobox/ComboboxItems.tsx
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
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Combobox.Items

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Combobox.Items
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Combobox.Items"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 54062 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7055 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. _Effort: small._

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
  p0["Spinner"] --> c["Combobox.Items"]
  c --> u0["A11yCombobox"]
  c --> u1["ComboboxWithinDialog"]
```

**Components built on Combobox.Items**

- [A11yCombobox](spark-a11ycombobox.md)
- [ComboboxWithinDialog](spark-comboboxwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Combobox.Items
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Combobox.Items: [0.93, 0.50] radius: 8, color: #1a7f37
    Conversations: [0.42, 0.43]
    AlertList: [0.40, 0.65]
    List: [0.40, 0.36]
    NavigationMenuList: [0.39, 0.24]
    Dropdown.Items: [0.36, 0.45]
    Ol · docs: [0.36, 0.10]
    Ol · naive-ui: [0.36, 0.39]
    Ul: [0.36, 0.10]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Conversations](../ant-design-x/ant-design-x-conversations.md) | @ant-design/x | React | 75.3 | Both are lists. Both can appear only sometimes, have a list that can show content, and have text that can show content. | Only this one has a list that can show that it is busy, and has text in a status. Only Conversations has a separator in a list and text in a separator. |
| [AlertList](../rhodist-pilot-known-components/fixture-feature-vue-jsx-alertlist.md) | @fixture/feature-vue-jsx | Vue | 88.5 | Both are lists. Both can show that it is busy and appear only sometimes, have a list that can show content, and have room for content in a list. | Only this one has a list that can show that it is busy, has text that can show content, and has a status in a list. Only AlertList has text that can show that it is busy, and has a list that can carry a label. |
| [List](../rhodist-pilot-naive-ui/naive-ui-list.md) | naive-ui | Vue | 71.4 | Both are lists. Both can appear only sometimes, have a list that can show content, and have room for content in a list. | Only this one has a list that can show that it is busy, has text that can show content, and has a status in a list. |
| [NavigationMenuList](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both are lists. Both can appear only sometimes, have a list that can show content, and have room for content in a list. | Only this one has a list that can show that it is busy, has text that can show content, and has a status in a list. Only NavigationMenuList has room for content. |
| [Dropdown.Items](spark-ui-components-dropdown-items.md) | @spark-ui/components | React | 76.7 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one has a list that can show that it is busy, has text that can show content, and has a status in a list. |
| [Ol · docs](../rhodist-pilot-bits-ui/docs-ol.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one has a list that can show that it is busy, has text that can show content, and has a status in a list. |
| [Ol · naive-ui](../rhodist-pilot-naive-ui/naive-ui-ol.md) | naive-ui | Vue | 73.1 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one has a list that can show that it is busy, has text that can show content, and has a status in a list. |
| [Ul](../rhodist-pilot-bits-ui/docs-ul.md) | docs | Svelte | 55.4 | Both are lists. Both have a list that can show content, and have room for content in a list. | Only this one has a list that can show that it is busy, has text that can show content, and has a status in a list. |
