---
name: NavigationMenuTrigger
repository: rhodist-pilot/primitives
source: packages/react/navigation-menu/src/navigation-menu.tsx
framework: React
written or installed: written
owner: none
score: 74.34
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.1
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationMenuTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7692, 0.5000, 0.6333, 1.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeNavigationMenu, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 34.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **File size.** The component is 1118 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 26 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `navigation-menu.tsx:771`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FocusGroupItem"] --> c["NavigationMenuTrigger"]
  p1["Primitive.button"] --> c
  p2["VisuallyHiddenPrimitive.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuTrigger · radix-ui/react-navigation-menu: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuTrigger · bits-ui: [0.60, 0.45]
    DatePickerTrigger: [0.47, 0.31]
    DateRangePickerTrigger: [0.47, 0.31]
    PopoverTrigger: [0.47, 0.48]
    CollapsibleTrigger: [0.46, 0.37]
    DropdownMenuTrigger: [0.42, 0.59]
    Accordion.ItemTrigger: [0.42, 0.58]
    DialogTrigger: [0.40, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can react to hover, control another part and open and close, and have text that can control another part. | Only this one can appear elsewhere on the page. Only NavigationMenuTrigger · bits-ui has a button that can take focus, and has room for content in a button and room for content in text. Not found in this one: what it is for. |
| [DatePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one can appear elsewhere on the page, and has text that can control another part and show content. Only DatePickerTrigger has a button that can open a popup, and has room for content in a button and room for content. Not found in either: what it is for. |
| [DateRangePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one can appear elsewhere on the page, and has text that can control another part and show content. Only DateRangePickerTrigger has a button that can open a popup, and has room for content in a button and room for content. Not found in either: what it is for. |
| [PopoverTrigger](../rhodist-pilot-bits-ui/bits-ui-popovertrigger.md) | bits-ui | Svelte | 73.0 | Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one can appear elsewhere on the page, and has text that can control another part and show content. Only PopoverTrigger has a button that can open a popup, and has room for content in a button and room for content. Not found in either: what it is for. |
| [CollapsibleTrigger](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one can appear elsewhere on the page, has a button that can react to hover, and has text that can control another part. Only CollapsibleTrigger has room for content in a button and room for content. Not found in this one: what it is for. |
| [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one can appear elsewhere on the page, has a button that can react to hover, and has text that can control another part. Only DropdownMenuTrigger has a button that can open a popup. Not found in this one: what it is for. |
| [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can react to hover and respond to keys, and has text that can control another part. Only Accordion.ItemTrigger has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [DialogTrigger](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one can appear elsewhere on the page, has a button that can react to hover, and has text that can control another part. Only DialogTrigger has a button that can open a popup, and has room for content in a button and room for content. Not found in this one: what it is for. |
