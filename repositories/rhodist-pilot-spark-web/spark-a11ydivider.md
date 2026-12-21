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
rhodist version: source-42e1f44fabbe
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

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 31.4 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @radix-ui/react-slot. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    MenuSeparator: [0.49, 0.59]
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
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 59.9 | Both have a separator that can show content and run in a set direction. | This one is a region and MenuSeparator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 83.3 | Both have a separator that can show content and run in a set direction. | This one is a region and Separator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [ToolbarSeparator](../mui-base-ui/base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both have a separator that can show content and run in a set direction. | This one is a region and ToolbarSeparator is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. |
| [Divider](spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both have a separator that can show content and run in a set direction. | This one is a region and Divider is a separator. Only this one has text that can show content, and has a separator in a region and text in a region. Only Divider has room for content. |
