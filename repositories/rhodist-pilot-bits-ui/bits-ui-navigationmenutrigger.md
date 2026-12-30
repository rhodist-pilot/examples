---
name: NavigationMenuTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 71.31
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NavigationMenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NavigationMenuTrigger"]{1.0000, 1.0000, 0.7500, 0.1191, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, children, child, ref, tabindex. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 82.0 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Mounted"] --> c["NavigationMenuTrigger"]
  p1["VisuallyHidden"] --> c
  c --> u0["SsrIdsTest"]
```

**Components built on NavigationMenuTrigger**

- [SsrIdsTest](bits-ui-ssridstest.md)

## Similarity

```mermaid
quadrantChart
    title NavigationMenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuTrigger · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsibleTrigger: [0.63, 0.42]
    AccordionTrigger: [0.60, 0.43]
    NavigationMenuTrigger · radix-ui/react-navigation-menu: [0.60, 0.55]
    DialogTrigger: [0.58, 0.42]
    DropdownMenuTrigger: [0.53, 0.64]
    DialogClose: [0.51, 0.42]
    ToolbarButton: [0.51, 0.50]
    Accordion.ItemTrigger: [0.51, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CollapsibleTrigger](bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has a button that can react to hover and take focus, and has text that can control another part. |
| [AccordionTrigger](bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can open and close, respond to keys, take focus and be disabled. | Only this one has a button that can react to hover and control another part, and has text that can control another part. |
| [NavigationMenuTrigger · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenutrigger.md) | @radix-ui/react-navigation-menu | React | 74.3 | Both have a button that can react to hover, control another part and open and close, and have text that can control another part. | Only this one has a button that can take focus, and has room for content in a button and room for content in text. Only NavigationMenuTrigger · @radix-ui/react-navigation-menu can appear elsewhere on the page. Not found in NavigationMenuTrigger · @radix-ui/react-navigation-menu: what it is for. |
| [DialogTrigger](bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has a button that can react to hover and take focus, and has text that can control another part. Only DialogTrigger has a button that can open a popup. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both are buttons. Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has a button that can react to hover and take focus, and has text that can control another part. Only DropdownMenuTrigger has a button that can open a popup. |
| [DialogClose](bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can react to hover and control another part, and has text that can control another part. |
| [ToolbarButton](bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can react to hover and control another part, and has text that can control another part. |
| [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can react to hover and respond to keys, and has text that can control another part. Only Accordion.ItemTrigger has an icon that can show content and draw a picture. |
