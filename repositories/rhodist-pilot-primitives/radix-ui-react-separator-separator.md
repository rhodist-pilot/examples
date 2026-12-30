---
name: Separator
repository: rhodist-pilot/primitives
source: packages/react/separator/src/separator.tsx
framework: React
written or installed: written
owner: none
score: 87.75
findings:
  - component description
  - edge case coverage
  - input defaults
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Separator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Separator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Separator"]{1.0000, 1.0000, 0.9000, 0.3571, 0.7000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["Separator"]
  c --> u0["ToolbarSeparator"]
```

**Components built on Separator**

- [ToolbarSeparator](radix-ui-react-toolbar-toolbarseparator.md)

## Similarity

```mermaid
quadrantChart
    title Separator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Separator · radix-ui/react-separator: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSeparator: [0.32, 0.22]
    Divider: [0.32, 0.44]
    DropdownMenuSeparator: [0.32, 0.24]
    Menu.Separator: [0.32, 0.24]
    MenubarSeparator: [0.32, 0.20]
    MenuSeparator: [0.32, 0.05]
    Separator · base-ui/react: [0.32, 0.44]
    TabList: [0.32, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSeparator](radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both can run in a set direction and show content. | Not found in this one: what it is for. |
| [Divider](../rhodist-pilot-spark-web/spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both can run in a set direction and show content. | Not found in this one: what it is for. |
| [DropdownMenuSeparator](radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both can run in a set direction and show content. | Not found in this one: what it is for. |
| [Menu.Separator](../rhodist-pilot-spark-web/spark-ui-components-menu-separator.md) | @spark-ui/components | React | 72.4 | Both can run in a set direction and show content. | Not found in this one: what it is for. |
| [MenubarSeparator](radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both can run in a set direction and show content. | Not found in this one: what it is for. |
| [MenuSeparator](radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 60.7 | Both can run in a set direction and show content. | Not found in this one: what it is for. |
| [Separator · @base-ui/react](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 84.3 | Both can run in a set direction and show content. | Not found in this one: what it is for. |
| [TabList](../rhodist-pilot-headlessui/headlessui-vue-tablist.md) | @headlessui/vue | Vue | 83.6 | Both can run in a set direction and show content. | Not found in this one: what it is for. |
