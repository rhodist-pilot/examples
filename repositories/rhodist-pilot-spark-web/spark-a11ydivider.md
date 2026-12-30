---
name: A11yDivider
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Divider.tsx
framework: React
written or installed: written
owner: none
score: 54.61
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# A11yDivider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yDivider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yDivider"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 31.4 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, @radix-ui/react-slot. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Divider"] --> c["A11yDivider"]
  p1["Divider.Content"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yDivider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yDivider: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSeparator: [0.49, 0.77]
    DropdownMenuSeparator: [0.49, 0.79]
    Menu.Separator: [0.49, 0.80]
    MenubarSeparator: [0.49, 0.75]
    MenuSeparator: [0.49, 0.60]
    Separator: [0.49, 0.97]
    ToolbarSeparator: [0.49, 0.93]
    Divider: [0.49, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a separator that can show content and run in a set direction. | This one is a region and ContextMenuSeparator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [DropdownMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a separator that can show content and run in a set direction. | This one is a region and DropdownMenuSeparator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [Menu.Separator](spark-ui-components-menu-separator.md) | @spark-ui/components | React | 72.4 | Both have a separator that can show content and run in a set direction. | This one is a region and Menu.Separator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [MenubarSeparator](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both have a separator that can show content and run in a set direction. | This one is a region and MenubarSeparator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 60.7 | Both have a separator that can show content and run in a set direction. | This one is a region and MenuSeparator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 84.3 | Both have a separator that can show content and run in a set direction. | This one is a region and Separator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [ToolbarSeparator](../mui-base-ui/base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both have a separator that can show content and run in a set direction. | This one is a region and ToolbarSeparator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [Divider](spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both have a separator that can show content and run in a set direction. | This one is a region and Divider is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. Only Divider has room for content. |
