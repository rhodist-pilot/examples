---
name: SelectItemText
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 67.48
findings:
  - component description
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
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.4.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SelectItemText

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectItemText
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectItemText"]{1.0000, 0.8000, 0.0714, 0.7800, 0.5000, 0.5667, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeSelect, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._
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

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.span"] --> c["SelectItemText"]
```

## Similarity

```mermaid
quadrantChart
    title SelectItemText
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectItemText: [0.93, 0.50] radius: 8, color: #1a7f37
    Title: [0.39, 0.61]
    Composite: [0.34, 0.78]
    Field: [0.34, 0.66]
    FloatingOverlay: [0.34, 0.88]
    FormFieldsProvider: [0.34, 0.44]
    NavigationMenuSub: [0.34, 0.60]
    PortalGroup: [0.34, 0.57]
    SelectLabel: [0.34, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Title](../compose-material3/material3-title.md) | material3 | Jetpack Compose | 74.3 | Both can appear elsewhere on the page, and have text. | Only this one has text that can show content. Not found in this one: what it is for. |
| [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) | @floating-ui/react | React | 84.0 | Both can appear elsewhere on the page and show content. | Only this one has text that can show content. Not found in this one: what it is for. Not found in Composite: what it is for and what it is made of. |
| [Field](../rhodist-pilot-headlessui/headlessui-react-field.md) | @headlessui/react | React | 76.8 | Both can appear elsewhere on the page and show content. | Only this one has text that can show content. Not found in this one: what it is for. Not found in Field: what it is for and what it is made of. |
| [FloatingOverlay](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) | @floating-ui/react | React | 90.4 | Both can appear elsewhere on the page and show content. | Only this one has text that can show content. Not found in this one: what it is for. Not found in FloatingOverlay: what it is for and what it is made of. |
| [FormFieldsProvider](../rhodist-pilot-headlessui/headlessui-react-formfieldsprovider.md) | @headlessui/react | React | 63.8 | Both can appear elsewhere on the page and show content. | Only this one has text that can show content. Not found in this one: what it is for. Not found in FormFieldsProvider: what it is for and what it is made of. |
| [NavigationMenuSub](radix-ui-react-navigation-menu-navigationmenusub.md) | @radix-ui/react-navigation-menu | React | 73.3 | Both can appear elsewhere on the page and show content. | Only this one has text that can show content. Not found in this one: what it is for. Not found in NavigationMenuSub: what it is for and what it is made of. |
| [PortalGroup](../rhodist-pilot-headlessui/headlessui-react-portalgroup.md) | @headlessui/react | React | 71.9 | Both can appear elsewhere on the page and show content. | Only this one has text that can show content. Not found in this one: what it is for. Not found in PortalGroup: what it is for and what it is made of. |
| [SelectLabel](radix-ui-react-select-selectlabel.md) | @radix-ui/react-select | React | 67.5 | Both can appear elsewhere on the page and show content. | Only this one has text that can show content. Not found in this one: what it is for. Not found in SelectLabel: what it is for and what it is made of. |
