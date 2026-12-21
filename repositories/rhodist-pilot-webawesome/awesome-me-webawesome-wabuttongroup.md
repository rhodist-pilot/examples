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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: label. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaButtonGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaButtonGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterDropdownList: [0.17, 0.37]
    MenuFilterList: [0.17, 0.58]
    WaToastItem: [0.17, 0.46]
    Tooltip: [0.17, 0.48]
    PopoverButton: [0.16, 0.58]
    TabGroup: [0.16, 0.58]
    HoverCardTrigger: [0.15, 0.40]
    FocusSentinel: [0.15, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilterDropdownList](../mui-base-ui/base-ui-react-filterdropdownlist.md) | @base-ui/react | React | 67.5 | Both can react to focus, react to hover and show content. | Only FilterDropdownList can take focus and be pressed. Not found in either: what it is for. |
| [MenuFilterList](../mui-base-ui/base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both can react to focus, react to hover and show content. | Only MenuFilterList can take focus and be pressed. Not found in this one: what it is for. |
| [WaToastItem](awesome-me-webawesome-watoastitem.md) | @awesome.me/webawesome | Lit | 72.6 | Both can react to focus, react to hover and show content. | Only WaToastItem has a button that can carry a label and be pressed. Not found in either: what it is for. |
| [Tooltip](../rhodist-pilot-acme-design-system/acme-react-tooltip.md) | @acme/react | React | 73.7 | Both can react to focus, react to hover and show content. | Only Tooltip can appear only sometimes, has text that can carry a description, and has a tooltip in text. Not found in this one: what it is for. |
| [PopoverButton](../rhodist-pilot-headlessui/headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both can react to focus and show content. | Only this one can react to hover. Only PopoverButton can be hidden and appear only sometimes. Not found in this one: what it is for. Not found in PopoverButton: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both can react to focus and show content. | Only this one can react to hover. Only TabGroup can appear only sometimes. Not found in this one: what it is for. |
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.0 | Both can react to focus, react to hover and show content. | Only HoverCardTrigger can appear only sometimes, and has a link that can be pressed and go somewhere. Not found in this one: what it is for. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both can react to focus. | Only this one can react to hover and show content. Only FocusSentinel can appear only sometimes. Not found in this one: what it is for. |
