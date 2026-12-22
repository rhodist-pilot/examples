---
name: SelectValue
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 70.81
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.4.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SelectValue

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectValue
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectValue"]{1.0000, 0.7500, 0.0714, 0.7800, 0.5000, 0.5667, 1.0000, 1.0000, 0.4000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: placeholder, \_\_scopeSelect, className, style, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: placeholder (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.span"] --> c["SelectValue"]
  p1["React.Fragment"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SelectValue
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectValue: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectArrow: [0.58, 0.43]
    Title: [0.57, 0.56]
    AlertDialogPortal: [0.55, 0.50]
    CursorHandle: [0.55, 0.57]
    DialogPortal: [0.55, 0.50]
    Follower: [0.55, 0.46]
    ListboxOptions: [0.55, 0.62]
    MenuItems: [0.55, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectArrow](radix-ui-react-select-selectarrow.md) | @radix-ui/react-select | React | 66.5 | Both are text. Both can appear elsewhere on the page, appear only sometimes and show content, and have text. | Only this one has room for content in text. Only SelectArrow has an icon that can show content, and has room for content in an icon and an icon in text. |
| [Title](../compose-material3/material3-title.md) | material3 | Jetpack Compose | 74.3 | Both are text. Both can appear elsewhere on the page, and have text. | Only this one can appear only sometimes and show content, and has room for content in text. |
| [AlertDialogPortal](radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in AlertDialogPortal: what it is for and what it is made of. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in CursorHandle: what it is for and what it is made of. |
| [DialogPortal](radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in DialogPortal: what it is for and what it is made of. |
| [Follower](../vueuc/vueuc-follower.md) | vueuc | Vue | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in Follower: what it is for and what it is made of. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-react-listboxoptions.md) | @headlessui/react | React | 77.7 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in ListboxOptions: what it is for and what it is made of. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-react-menuitems.md) | @headlessui/react | React | 76.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in MenuItems: what it is for and what it is made of. |
