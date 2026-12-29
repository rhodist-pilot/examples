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
rhodist version: source-104857db1256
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

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeSelect. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 20 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 54.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 43 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1590 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 5 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `select.tsx:456`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:456`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1235`: Using a spread operator here creates a new object unnecessarily.
  - `select.tsx:1547`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1547`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
