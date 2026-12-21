---
name: MenuAnchor
repository: rhodist-pilot/primitives
source: packages/react/menu/src/menu.tsx
framework: React
written or installed: written
owner: none
score: 54.84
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
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuAnchor

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuAnchor
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuAnchor"]{1.0000, 0.8000, 0.0714, 0.0000, 0.5000, 0.5667, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeMenu. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 17 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 36253 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 31. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1082 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["PopperPrimitive.Anchor"] --> c["MenuAnchor"]
  c --> u0["ContextMenuTrigger"]
  c --> u1["DropdownMenuTrigger"]
  c --> u2["MenubarTrigger"]
  c --> u3["MenuSubTrigger"]
```

**Components built on MenuAnchor**

- [ContextMenuTrigger](radix-ui-react-context-menu-contextmenutrigger.md)
- [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md)
- [MenubarTrigger](radix-ui-react-menubar-menubartrigger.md)
- [MenuSubTrigger](radix-ui-react-menu-menusubtrigger.md)

## Similarity

```mermaid
quadrantChart
    title MenuAnchor
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuAnchor: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRadioGroup: [0.32, 0.50]
    Accordion: [0.32, 0.62]
    AccordionContent: [0.32, 0.72]
    AccordionDemoTransitions: [0.32, 0.49]
    AccordionItem: [0.32, 0.73]
    AccordionMountAnimationTest: [0.32, 0.79]
    AccordionMultiTest: [0.32, 0.81]
    AccordionSingleForceMountTest: [0.32, 0.79]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yRadioGroup](../rhodist-pilot-spark-web/spark-a11yradiogroup.md) | spark | React | 54.6 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Accordion: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionContent: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoTransitions: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionItem: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
