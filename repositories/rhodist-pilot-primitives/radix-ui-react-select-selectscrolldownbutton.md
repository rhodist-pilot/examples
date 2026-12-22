---
name: SelectScrollDownButton
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 69.01
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.4.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SelectScrollDownButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectScrollDownButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectScrollDownButton"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7800, 0.5000, 0.5667, 1.0000, 0.0000, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeSelect. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 20 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 54563 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7103 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 43. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1590 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 5 errors. This does not affect the score. _Effort: medium._
  - `select.tsx:456`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:456`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1235`: Using a spread operator here creates a new object unnecessarily.
  - `select.tsx:1547`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1547`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["SelectScrollDownButton"]
  p1["SelectScrollButtonImpl"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SelectScrollDownButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectScrollDownButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Cell: [0.36, 0.42]
    Ellipsis: [0.36, 0.33]
    NPerformantEllipsis: [0.36, 0.52]
    SelectScrollUpButton: [0.35, 0.50]
    SparkAwarenessCard: [0.32, 0.70]
    DropdownMenu: [0.28, 0.50]
    DropdownOption: [0.28, 0.40]
    NavigationMenuViewport: [0.27, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can react to hover, appear elsewhere on the page, be pressed and appear only sometimes. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can react to hover, appear elsewhere on the page, be pressed and appear only sometimes. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. |
| [NPerformantEllipsis](../rhodist-pilot-naive-ui/naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both can react to hover, appear elsewhere on the page, be pressed and appear only sometimes. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. |
| [SelectScrollUpButton](radix-ui-react-select-selectscrollupbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, appear elsewhere on the page, be hidden and be pressed. | Not found in either: what it is for and what it is made of. |
| [SparkAwarenessCard](../rhodist-pilot-spark-ios/sparkcomponentcard-sparkawarenesscard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can appear elsewhere on the page, be hidden, be pressed and appear only sometimes. | Only this one can react to hover and show content. Not found in this one: what it is for and what it is made of. Not found in SparkAwarenessCard: what it is for. |
| [DropdownMenu](../rhodist-pilot-naive-ui/naive-ui-dropdownmenu.md) | naive-ui | Vue | 69.2 | Both can react to hover, appear elsewhere on the page, be hidden and be pressed. | Only DropdownMenu can scroll, and has an icon that can draw a picture. Not found in this one: what it is for and what it is made of. Not found in DropdownMenu: what it is for. |
| [DropdownOption](../rhodist-pilot-naive-ui/naive-ui-dropdownoption.md) | naive-ui | Vue | 63.3 | Both can react to hover, appear elsewhere on the page, be hidden and be pressed. | Only DropdownOption can scroll, and has an icon that can draw a picture. Not found in this one: what it is for and what it is made of. Not found in DropdownOption: what it is for. |
| [NavigationMenuViewport](radix-ui-react-navigation-menu-navigationmenuviewport.md) | @radix-ui/react-navigation-menu | React | 73.1 | Both can react to hover, appear elsewhere on the page, appear only sometimes and show content. | Only this one can be hidden and be pressed. Not found in this one: what it is for and what it is made of. Not found in NavigationMenuViewport: what it is for. |
