---
name: Dropdown
repository: rhodist-pilot/naive-ui
source: src/dropdown/src/Dropdown.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.92
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - simple functions
  - small files
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Dropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["Dropdown"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 0.7008, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 133730 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19123 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 275.7 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 477 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NPopover"] --> c["Dropdown"]
  c --> u0["NSubmenu"]
  c --> u1["SelectionMenu"]
```

**Components built on Dropdown**

- [NSubmenu](naive-ui-nsubmenu.md)
- [SelectionMenu](naive-ui-selectionmenu.md)

## Similarity

```mermaid
quadrantChart
    title Dropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuViewport: [0.35, 0.59]
    Cell: [0.27, 0.44]
    Ellipsis: [0.27, 0.34]
    NPerformantEllipsis: [0.27, 0.54]
    AlertDialogPortal: [0.27, 0.55]
    CursorHandle: [0.27, 0.61]
    DialogPortal: [0.27, 0.55]
    Follower: [0.27, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuViewport](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuviewport.md) | @radix-ui/react-navigation-menu | React | 73.1 | Both can react to hover, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [Cell](naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can react to hover, appear elsewhere on the page, appear only sometimes and show content. | Only Cell has text that can be pressed. Not found in this one: what it is for. |
| [Ellipsis](naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can react to hover, appear elsewhere on the page, appear only sometimes and show content. | Only Ellipsis has text that can be pressed. Not found in this one: what it is for. |
| [NPerformantEllipsis](naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both can react to hover, appear elsewhere on the page, appear only sometimes and show content. | Only NPerformantEllipsis has text that can be pressed. Not found in this one: what it is for. |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in AlertDialogPortal: what it is for and what it is made of. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in CursorHandle: what it is for and what it is made of. |
| [DialogPortal](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in DialogPortal: what it is for and what it is made of. |
| [Follower](../vueuc/vueuc-follower.md) | vueuc | Vue | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in Follower: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
