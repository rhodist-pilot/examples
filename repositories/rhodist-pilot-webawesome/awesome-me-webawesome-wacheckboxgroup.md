---
name: WaCheckboxGroup
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/checkbox-group/checkbox-group.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 78.49
findings:
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - no known vulnerabilities
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaCheckboxGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaCheckboxGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaCheckboxGroup"]{1.0000, 1.0000, 0.8214, 0.2857, 0.7000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 151.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: withHint / withLabel. Combine them into a single input that lists the options. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: hint, label. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaCheckboxGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaCheckboxGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup · spark-ui/components: [0.65, 0.58]
    A11yCheckbox: [0.50, 0.10]
    BadgeGroup: [0.45, 0.50]
    ChipGroup: [0.45, 0.63]
    Dropdown.Group: [0.45, 0.52]
    Input.OTP: [0.44, 0.30]
    Combobox.Group: [0.44, 0.53]
    CheckboxGroup · bits-ui: [0.44, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-checkboxgroup.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a description, carry a label and show content, and have room for content in a group. | Only this one has text that can be hidden and show content. |
| [A11yCheckbox](../rhodist-pilot-spark-web/spark-a11ycheckbox.md) | spark | React | 54.6 | Both have a group that can carry a description, carry a label and show content, and have text that can show content. | This one is a group and A11yCheckbox is a region. Only this one has text that can be hidden, and has room for content in a group. Only A11yCheckbox can appear only sometimes, and has a group in a region and text in a region. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description, and has text that can be hidden and show content. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description, and has text that can be hidden and show content. |
| [Dropdown.Group](../rhodist-pilot-spark-web/spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description, and has text that can be hidden and show content. |
| [Input.OTP](../rhodist-pilot-ant-design/antd-input-otp.md) | antd | React | 66.3 | Both are groups. Both have text that can be hidden and show content, and have text in a group and a group. | Only this one has a group that can carry a description and carry a label, and has room for content in text. Only Input.OTP can appear only sometimes. |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description, and has text that can be hidden and show content. Only Combobox.Group can appear only sometimes. |
| [CheckboxGroup · bits-ui](../rhodist-pilot-bits-ui/bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description, and has text that can be hidden and show content. Only CheckboxGroup · bits-ui can appear only sometimes, and has room for content. |
