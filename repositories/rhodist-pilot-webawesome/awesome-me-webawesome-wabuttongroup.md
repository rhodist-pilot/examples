---
name: WaButtonGroup
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/button-group/button-group.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.19
findings:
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
rhodist version: source-253f0ffe9790
---

# WaButtonGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaButtonGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["WaButtonGroup"]{1.0000, 0.8000, 0.2857, 0.7400, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: label. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaButtonGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaButtonGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterDropdownList: [0.17, 0.39]
    MenuFilterList: [0.17, 0.58]
    WaToastItem: [0.17, 0.46]
    Tooltip: [0.17, 0.48]
    PopoverButton: [0.16, 0.58]
    TabGroup: [0.16, 0.58]
    HoverCardTrigger: [0.15, 0.41]
    FocusSentinel: [0.15, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilterDropdownList](../mui-base-ui/base-ui-react-filterdropdownlist.md) | @base-ui/react | React | 68.6 | Both can react to focus, react to hover and show content. | Only FilterDropdownList can take focus and be pressed. Not found in either: what it is for. |
| [MenuFilterList](../mui-base-ui/base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both can react to focus, react to hover and show content. | Only MenuFilterList can take focus and be pressed. Not found in this one: what it is for. |
| [WaToastItem](awesome-me-webawesome-watoastitem.md) | @awesome.me/webawesome | Lit | 72.6 | Both can react to focus, react to hover and show content. | Only WaToastItem has a button that can carry a label and be pressed. Not found in either: what it is for. |
| [Tooltip](../rhodist-pilot-acme-design-system/acme-react-tooltip.md) | @acme/react | React | 73.7 | Both can react to focus, react to hover and show content. | Only Tooltip can appear only sometimes, has text that can carry a description, and has a tooltip in text. Not found in this one: what it is for. |
| [PopoverButton](../rhodist-pilot-headlessui/headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both can react to focus and show content. | Only this one can react to hover. Only PopoverButton can be hidden and appear only sometimes. Not found in this one: what it is for. Not found in PopoverButton: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both can react to focus and show content. | Only this one can react to hover. Only TabGroup can appear only sometimes. Not found in this one: what it is for. |
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.8 | Both can react to focus, react to hover and show content. | Only HoverCardTrigger can appear only sometimes, and has a link that can be pressed and go somewhere. Not found in this one: what it is for. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both can react to focus. | Only this one can react to hover and show content. Only FocusSentinel can appear only sometimes. Not found in this one: what it is for. |
