---
name: Meter.Value
repository: rhodist-pilot/spark-web
source: packages/components/src/meter/MeterValue.tsx
framework: React
written or installed: written
owner: none
score: 74.75
findings:
  - component description
  - edge case coverage
  - element access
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

# Meter.Value

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Meter.Value
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Meter.Value"]{1.0000, 0.6667, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 39.2 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, class-variance-authority. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseMeter.Value"] --> c["Meter.Value"]
  c --> u0["A11yMeter"]
```

**Components built on Meter.Value**

- [A11yMeter](spark-a11ymeter.md)

## Similarity

```mermaid
quadrantChart
    title Meter.Value
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Meter.Value: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxIcon: [0.63, 0.66]
    ItemIndicator: [0.63, 0.62]
    MenuCheckboxItemIndicator: [0.63, 0.70]
    MenuRadioItemIndicator: [0.63, 0.70]
    MeterValue: [0.63, 0.64]
    NavigationMenuIcon: [0.63, 0.66]
    ProgressValue: [0.63, 0.64]
    SelectIcon: [0.63, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden and show content. | Not found in this one: what it is for. Not found in ComboboxIcon: what it is for and what it is made of. |
| [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md) | @base-ui/react | React | 82.1 | Both have text that can be hidden and show content. | Not found in this one: what it is for. Not found in ItemIndicator: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](../mui-base-ui/base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Not found in this one: what it is for. Not found in MenuCheckboxItemIndicator: what it is for and what it is made of. |
| [MenuRadioItemIndicator](../mui-base-ui/base-ui-react-menuradioitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Not found in this one: what it is for. Not found in MenuRadioItemIndicator: what it is for and what it is made of. |
| [MeterValue](../mui-base-ui/base-ui-react-metervalue.md) | @base-ui/react | React | 83.2 | Both have text that can be hidden and show content. | Not found in this one: what it is for. Not found in MeterValue: what it is for and what it is made of. |
| [NavigationMenuIcon](../mui-base-ui/base-ui-react-navigationmenuicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden and show content. | Not found in this one: what it is for. Not found in NavigationMenuIcon: what it is for and what it is made of. |
| [ProgressValue](../mui-base-ui/base-ui-react-progressvalue.md) | @base-ui/react | React | 83.2 | Both have text that can be hidden and show content. | Not found in this one: what it is for. Not found in ProgressValue: what it is for and what it is made of. |
| [SelectIcon](../mui-base-ui/base-ui-react-selecticon.md) | @base-ui/react | React | 90.1 | Both have text that can be hidden and show content. | Not found in this one: what it is for. Not found in SelectIcon: what it is for and what it is made of. |
