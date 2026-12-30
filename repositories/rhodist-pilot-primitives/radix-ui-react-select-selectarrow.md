---
name: SelectArrow
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 66.54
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
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.4.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SelectArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectArrow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectArrow"]{1.0000, 0.8000, 0.0714, 0.7800, 0.5000, 0.5667, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeSelect. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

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
  p0["PopperPrimitive.Arrow"] --> c["SelectArrow"]
```

## Similarity

```mermaid
quadrantChart
    title SelectArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectValue: [0.58, 0.57]
    ContextMenuArrow: [0.50, 0.57]
    DropdownMenuArrow: [0.50, 0.59]
    HoverCardArrow: [0.50, 0.48]
    MenuArrow: [0.50, 0.30]
    MenubarArrow: [0.50, 0.55]
    PopoverArrow: [0.50, 0.56]
    PopperArrow: [0.50, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectValue](radix-ui-react-select-selectvalue.md) | @radix-ui/react-select | React | 70.8 | Both are text. Both can appear elsewhere on the page, appear only sometimes and show content, and have text. | Only this one has an icon that can show content, and has room for content in an icon and an icon in text. Only SelectValue has room for content in text. |
| [ContextMenuArrow](radix-ui-react-context-menu-contextmenuarrow.md) | @radix-ui/react-context-menu | React | 70.7 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | Only this one can appear elsewhere on the page. |
| [DropdownMenuArrow](radix-ui-react-dropdown-menu-dropdownmenuarrow.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | Only this one can appear elsewhere on the page. |
| [HoverCardArrow](radix-ui-react-hover-card-hovercardarrow.md) | @radix-ui/react-hover-card | React | 65.1 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | Only this one can appear elsewhere on the page. |
| [MenuArrow](radix-ui-react-menu-menuarrow.md) | @radix-ui/react-menu | React | 54.8 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | Only this one can appear elsewhere on the page. |
| [MenubarArrow](radix-ui-react-menubar-menubararrow.md) | @radix-ui/react-menubar | React | 69.8 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | Only this one can appear elsewhere on the page. |
| [PopoverArrow](radix-ui-react-popover-popoverarrow.md) | @radix-ui/react-popover | React | 70.4 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | Only this one can appear elsewhere on the page. |
| [PopperArrow](radix-ui-react-popper-popperarrow.md) | @radix-ui/react-popper | React | 65.5 | Both are text. Both can appear only sometimes, and have room for content in an icon, an icon in text and text. | Only this one can appear elsewhere on the page. |
