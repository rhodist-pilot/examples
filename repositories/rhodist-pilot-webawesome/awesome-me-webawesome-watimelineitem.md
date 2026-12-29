---
name: WaTimelineItem
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/timeline-item/timeline-item.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 78.15
findings:
  - boolean input hygiene
  - changelog
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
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

# WaTimelineItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaTimelineItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["WaTimelineItem"]{1.0000, 1.0000, 0.7500, 0.4286, 0.7400, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 23.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: role. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: withIcon / withOpposite. Combine them into a single input that lists the options. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: role. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaTimelineItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaTimelineItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxIcon: [0.63, 0.61]
    ItemIndicator: [0.63, 0.57]
    MenuCheckboxItemIndicator: [0.63, 0.65]
    MenuRadioItemIndicator: [0.63, 0.65]
    MeterValue: [0.63, 0.58]
    NavigationMenuIcon: [0.63, 0.61]
    ProgressValue: [0.63, 0.58]
    SelectIcon: [0.63, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden and show content. | Not found in ComboboxIcon: what it is for and what it is made of. |
| [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md) | @base-ui/react | React | 82.1 | Both have text that can be hidden and show content. | Not found in ItemIndicator: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](../mui-base-ui/base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Not found in MenuCheckboxItemIndicator: what it is for and what it is made of. |
| [MenuRadioItemIndicator](../mui-base-ui/base-ui-react-menuradioitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Not found in MenuRadioItemIndicator: what it is for and what it is made of. |
| [MeterValue](../mui-base-ui/base-ui-react-metervalue.md) | @base-ui/react | React | 83.2 | Both have text that can be hidden and show content. | Not found in MeterValue: what it is for and what it is made of. |
| [NavigationMenuIcon](../mui-base-ui/base-ui-react-navigationmenuicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden and show content. | Not found in NavigationMenuIcon: what it is for and what it is made of. |
| [ProgressValue](../mui-base-ui/base-ui-react-progressvalue.md) | @base-ui/react | React | 83.2 | Both have text that can be hidden and show content. | Not found in ProgressValue: what it is for and what it is made of. |
| [SelectIcon](../mui-base-ui/base-ui-react-selecticon.md) | @base-ui/react | React | 90.1 | Both have text that can be hidden and show content. | Not found in SelectIcon: what it is for and what it is made of. |
