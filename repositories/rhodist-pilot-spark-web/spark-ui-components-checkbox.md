---
name: Checkbox
repository: rhodist-pilot/spark-web
source: packages/components/src/checkbox/Checkbox.tsx
framework: React
written or installed: written
owner: none
score: 81.2
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - no debug output
  - null tolerance
  - simple functions
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Checkbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Checkbox"]{1.0000, 1.0000, 0.7739, 0.7292, 0.8000, 0.1667, 0.6125, 0.8819, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._
- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, id, className, intent, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot), indeterminateIcon (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CheckboxInput"] --> c["Checkbox"]
  p1["CheckboxLabel"] --> c
  c --> u0["A11yCheckbox"]
  c --> u1["TableSelectionCheckbox"]
```

**Components built on Checkbox**

- [A11yCheckbox](spark-a11ycheckbox.md)
- [TableSelectionCheckbox](spark-ui-components-tableselectioncheckbox.md)

## Similarity

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Checkbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Code: [0.73, 0.28]
    Dropdown.Value: [0.73, 0.47]
    TableHeaderSelectionCheckbox: [0.73, 0.22]
    TableSelectionCheckbox: [0.73, 0.27]
    Text: [0.71, 0.34]
    PriceTag: [0.69, 0.03]
    SingleNumber: [0.69, 0.41]
    SlotMachineNumber: [0.69, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [Dropdown.Value](spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [TableHeaderSelectionCheckbox](spark-ui-components-tableheaderselectioncheckbox.md) | @spark-ui/components | React | 64.4 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [TableSelectionCheckbox](spark-ui-components-tableselectioncheckbox.md) | @spark-ui/components | React | 67.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [Text](../rhodist-pilot-naive-ui/naive-ui-text.md) | naive-ui | Vue | 71.7 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only Text has room for content. |
| [PriceTag](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has room for content in text. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has room for content in text. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has room for content in text. |
