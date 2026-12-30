---
name: DisclosureButton
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/disclosure/disclosure.ts
framework: Vue
written or installed: written
owner: none
score: 85.1
findings:
  - component description
  - edge case coverage
  - input documentation
  - simple functions
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DisclosureButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DisclosureButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DisclosureButton"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7400, 1.0000, 0.8750, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, disabled, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["DisclosureButton"] --> u0["Disclosure"]
```

**Components built on DisclosureButton**

- [Disclosure](playground-vue-disclosure.md)

## Similarity

```mermaid
quadrantChart
    title DisclosureButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DisclosureButton: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsibleTrigger · bits-ui: [0.36, 0.19]
    AccordionTrigger: [0.30, 0.33]
    CollapsibleTrigger · radix-ui/react-collapsible: [0.30, 0.37]
    Disclosure: [0.28, 0.03]
    DialogTrigger: [0.26, 0.19]
    DropdownMenuTrigger: [0.26, 0.41]
    MenuTrigger: [0.26, 0.27]
    NavigationMenuTrigger: [0.25, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CollapsibleTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both can open and close, control another part, respond to keys and be disabled. | Only CollapsibleTrigger · bits-ui can appear only sometimes, and has room for content in a button. Not found in this one: what it is for. |
| [AccordionTrigger](../rhodist-pilot-primitives/radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both can open and close, control another part, be disabled and be pressed. | Only this one can respond to keys. Not found in this one: what it is for. |
| [CollapsibleTrigger · @radix-ui/react-collapsible](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 77.6 | Both can open and close, control another part, be disabled and be pressed. | Only this one can respond to keys. Not found in this one: what it is for. |
| [Disclosure](playground-vue-disclosure.md) | playground-vue | Vue | 54.8 | Both can open and close, control another part, respond to keys and be disabled. | Not found in either: what it is for. |
| [DialogTrigger](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both can open and close, control another part, respond to keys and be disabled. | Only DialogTrigger can appear only sometimes, has a button that can open a popup, and has room for content in a button. Not found in this one: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both can open and close, control another part, respond to keys and be disabled. | Only DropdownMenuTrigger can appear only sometimes, and has a button that can open a popup. Not found in this one: what it is for. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both can open and close, control another part, respond to keys and be disabled. | Only MenuTrigger can appear only sometimes, has a button that can open a popup, and has room for content in a button. Not found in either: what it is for. |
| [NavigationMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenutrigger.md) | @radix-ui/react-navigation-menu | React | 74.3 | Both can open and close, control another part, respond to keys and be disabled. | Only NavigationMenuTrigger can appear elsewhere on the page and appear only sometimes, and has a button that can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
