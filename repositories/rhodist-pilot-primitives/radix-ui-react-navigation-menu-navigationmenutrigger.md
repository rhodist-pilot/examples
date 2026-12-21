---
name: NavigationMenuTrigger
repository: rhodist-pilot/primitives
source: packages/react/navigation-menu/src/navigation-menu.tsx
framework: React
written or installed: written
owner: none
score: 73
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# NavigationMenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationMenuTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7692, 0.5000, 0.6333, 1.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeNavigationMenu, disabled. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 34892 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **File size.** The component is 1118 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 26. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `navigation-menu.tsx:771`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    NavigationMenuTrigger · bits-ui: [0.60, 0.47]
    DatePickerTrigger: [0.47, 0.33]
    DateRangePickerTrigger: [0.47, 0.33]
    PopoverTrigger: [0.47, 0.50]
    CollapsibleTrigger: [0.46, 0.39]
    DropdownMenuTrigger: [0.42, 0.60]
    Accordion.ItemTrigger: [0.42, 0.60]
    DialogTrigger: [0.40, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can react to hover, control another part and open and close, and have text that can control another part. | Only this one can appear elsewhere on the page. Only NavigationMenuTrigger · bits-ui has a button that can take focus, and has room for content in a button and room for content in text. Not found in this one: what it is for. |
| [DatePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one can appear elsewhere on the page, and has text that can control another part and show content. Only DatePickerTrigger has a button that can open a popup, and has room for content in a button and room for content. Not found in either: what it is for. |
| [DateRangePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one can appear elsewhere on the page, and has text that can control another part and show content. Only DateRangePickerTrigger has a button that can open a popup, and has room for content in a button and room for content. Not found in either: what it is for. |
| [PopoverTrigger](../rhodist-pilot-bits-ui/bits-ui-popovertrigger.md) | bits-ui | Svelte | 73.0 | Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one can appear elsewhere on the page, and has text that can control another part and show content. Only PopoverTrigger has a button that can open a popup, and has room for content in a button and room for content. Not found in either: what it is for. |
| [CollapsibleTrigger](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one can appear elsewhere on the page, has a button that can react to hover, and has text that can control another part. Only CollapsibleTrigger has room for content in a button and room for content. Not found in this one: what it is for. |
| [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 78.9 | Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one can appear elsewhere on the page, has a button that can react to hover, and has text that can control another part. Only DropdownMenuTrigger has a button that can open a popup. Not found in this one: what it is for. |
| [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can react to hover and respond to keys, and has text that can control another part. Only Accordion.ItemTrigger has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [DialogTrigger](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one can appear elsewhere on the page, has a button that can react to hover, and has text that can control another part. Only DialogTrigger has a button that can open a popup, and has room for content in a button and room for content. Not found in this one: what it is for. |
