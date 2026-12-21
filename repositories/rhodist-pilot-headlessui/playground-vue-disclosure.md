---
name: Disclosure
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/disclosure/disclosure.vue
framework: Vue
written or installed: written
owner: none
score: 54.78
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Disclosure

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Disclosure
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Disclosure"]{1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Disclosure · @headlessui/vue"] --> c["Disclosure · playground-vue"]
  p1["DisclosureButton"] --> c
  p2["DisclosurePanel"] --> c
  p3["TransitionRoot"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Disclosure
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Disclosure: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsibleTrigger · bits-ui: [0.36, 0.70]
    AccordionTrigger: [0.30, 0.84]
    CollapsibleTrigger · radix-ui/react-collapsible: [0.30, 0.86]
    DisclosureButton: [0.28, 0.97]
    DialogTrigger: [0.26, 0.70]
    DropdownMenuTrigger: [0.26, 0.90]
    MenuTrigger: [0.26, 0.78]
    NavigationMenuTrigger: [0.25, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CollapsibleTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both can open and close, control another part, respond to keys and be disabled. | Only CollapsibleTrigger · bits-ui can appear only sometimes, and has room for content in a button. Not found in this one: what it is for. |
| [AccordionTrigger](../rhodist-pilot-primitives/radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both can open and close, control another part, be disabled and be pressed. | Only this one can respond to keys. Not found in this one: what it is for. |
| [CollapsibleTrigger · @radix-ui/react-collapsible](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 76.3 | Both can open and close, control another part, be disabled and be pressed. | Only this one can respond to keys. Not found in this one: what it is for. |
| [DisclosureButton](headlessui-vue-disclosurebutton.md) | @headlessui/vue | Vue | 85.1 | Both can open and close, control another part, respond to keys and be disabled. | Not found in either: what it is for. |
| [DialogTrigger](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both can open and close, control another part, respond to keys and be disabled. | Only DialogTrigger can appear only sometimes, has a button that can open a popup, and has room for content in a button. Not found in this one: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 78.9 | Both can open and close, control another part, respond to keys and be disabled. | Only DropdownMenuTrigger can appear only sometimes, and has a button that can open a popup. Not found in this one: what it is for. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both can open and close, control another part, respond to keys and be disabled. | Only MenuTrigger can appear only sometimes, has a button that can open a popup, and has room for content in a button. Not found in either: what it is for. |
| [NavigationMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenutrigger.md) | @radix-ui/react-navigation-menu | React | 73.0 | Both can open and close, control another part, respond to keys and be disabled. | Only NavigationMenuTrigger can appear elsewhere on the page and appear only sometimes, and has a button that can react to hover. Not found in either: what it is for. |
