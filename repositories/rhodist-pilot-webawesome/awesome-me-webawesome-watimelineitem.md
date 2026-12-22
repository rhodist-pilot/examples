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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 23506 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: role. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withIcon / withOpposite. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: role. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
