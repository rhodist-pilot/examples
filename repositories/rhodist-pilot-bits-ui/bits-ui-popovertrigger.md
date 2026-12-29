---
name: PopoverTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/popover/components/popover-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 72.96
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
rhodist version: source-104857db1256
---

# PopoverTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopoverTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["PopoverTrigger"]{1.0000, 1.0000, 0.7778, 0.1667, 0.0000, 0.7857, 0.9167, 1.0000, 0.6667, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: children, child, id, ref, type, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 83.2 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FloatingLayerAnchor"] --> c["PopoverTrigger"]
  c --> u0["DatePickerTrigger"]
  c --> u1["DateRangePickerTrigger"]
```

**Components built on PopoverTrigger**

- [DatePickerTrigger](bits-ui-datepickertrigger.md)
- [DateRangePickerTrigger](bits-ui-daterangepickertrigger.md)

## Similarity

```mermaid
quadrantChart
    title PopoverTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopoverTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DatePickerTrigger: [0.74, 0.33]
    DateRangePickerTrigger: [0.74, 0.33]
    DialogTrigger: [0.65, 0.39]
    MenuTrigger: [0.65, 0.47]
    DropdownMenuTrigger: [0.58, 0.61]
    LinkPreviewTrigger: [0.55, 0.38]
    CollapsibleTrigger: [0.55, 0.39]
    NavigationMenuTrigger: [0.49, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DatePickerTrigger](bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can open a popup, react to hover, control another part and open and close. | Not found in either: what it is for. |
| [DateRangePickerTrigger](bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can open a popup, react to hover, control another part and open and close. | Not found in either: what it is for. |
| [DialogTrigger](bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can react to hover. Not found in this one: what it is for. |
| [MenuTrigger](bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can react to hover. Not found in either: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can react to hover, and has room for content in a button and room for content. Not found in this one: what it is for. |
| [LinkPreviewTrigger](bits-ui-linkpreviewtrigger.md) | bits-ui | Svelte | 65.6 | Both have a button that can open a popup, react to hover, control another part and open and close. | Only this one has a button that can respond to keys and be disabled. Only LinkPreviewTrigger has a button that can react to focus. Not found in either: what it is for. |
| [CollapsibleTrigger](bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has a button that can open a popup and react to hover. Not found in this one: what it is for. |
| [NavigationMenuTrigger](bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one has a button that can open a popup. Only NavigationMenuTrigger has text that can control another part and show content, and has a button that can take focus. Not found in this one: what it is for. |
