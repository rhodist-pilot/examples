---
name: FloatingPortal
repository: mui/base-ui
source: floating-ui-react/components/FloatingPortal.mjs
framework: React
written or installed: installed
author: MUI Team
score: 70.95
findings:
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - semantic elements
  - simple functions
  - ssr compatibility
  - typed inputs
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FloatingPortal

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FloatingPortal
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["FloatingPortal"]{0.5000, 1.0000, 0.6000, 0.4286, 0.8572, 0.7167, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'render', 'className', 'style', 'children', 'container', 'portalOwnerRole', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, children, container, portalOwnerRole. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: render, className, style, children, container, portalOwnerRole. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 26. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `FloatingPortal.mjs:101`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `FloatingPortal.mjs:102`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `FloatingPortal.mjs:103`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 28203 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FocusGuard"] --> c["FloatingPortal"]
  p1["PortalContext.Provider"] --> c
  c --> u0["ComboboxPortal"]
  c --> u1["DialogPortal"]
  c --> u2["MenuPortal"]
  c --> u3["NavigationMenuPortal"]
  c --> u4["PopoverPortal"]
  c --> u5["SelectPortal"]
```

**Components built on FloatingPortal**

- [ComboboxPortal](base-ui-react-comboboxportal.md)
- [DialogPortal](base-ui-react-dialogportal.md)
- [MenuPortal](base-ui-react-menuportal.md)
- [NavigationMenuPortal](base-ui-react-navigationmenuportal.md)
- [PopoverPortal](base-ui-react-popoverportal.md)
- [SelectPortal](base-ui-react-selectportal.md)

## Similarity

```mermaid
quadrantChart
    title FloatingPortal
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FloatingPortal: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxPortal: [0.72, 0.79]
    Menu.Portal: [0.72, 0.63]
    MenuPortal: [0.72, 0.79]
    NavigationMenuPortal: [0.72, 0.79]
    PopoverPortal: [0.72, 0.79]
    SelectPortal: [0.72, 0.76]
    AlertDialog.Portal: [0.67, 0.44]
    Dialog.Portal: [0.67, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxPortal](base-ui-react-comboboxportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [Menu.Portal](../rhodist-pilot-spark-web/spark-ui-components-menu-portal.md) | @spark-ui/components | React | 79.0 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [MenuPortal](base-ui-react-menuportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [NavigationMenuPortal](base-ui-react-navigationmenuportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [PopoverPortal](base-ui-react-popoverportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [SelectPortal](base-ui-react-selectportal.md) | @base-ui/react | React | 86.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [AlertDialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-portal.md) | @spark-ui/components | React | 67.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only this one has room for content. Not found in either: what it is for. |
| [Dialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-dialog-portal.md) | @spark-ui/components | React | 67.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only this one has room for content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
