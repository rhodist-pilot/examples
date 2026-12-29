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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 54.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
