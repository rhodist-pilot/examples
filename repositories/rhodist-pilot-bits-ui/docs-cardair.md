---
name: CardAir
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/homepage/card-air.svelte
framework: Svelte
written or installed: written
owner: none
score: 52
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - import hygiene
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - token resolution safety
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CardAir

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CardAir
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CardAir"]{0.8889, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 5 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Design Token Compliance

- **Token fallbacks.** The styles have 1 design token reference with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 112.0 KB of code from outside its repository, mostly from tailwind-merge, phosphor-svelte, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Fan"] --> c["CardAir"]
  p1["HomeSlider"] --> c
  p2["Tabs.Content"] --> c
  p3["Tabs.List"] --> c
  p4["Tabs.Root"] --> c
  p5["Tabs.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CardAir
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CardAir: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuArrow: [0.26, 0.81]
    DropdownMenuArrow: [0.26, 0.83]
    HoverCardArrow: [0.26, 0.72]
    MenuArrow: [0.26, 0.55]
    MenubarArrow: [0.26, 0.80]
    PopoverArrow: [0.26, 0.81]
    PopperArrow: [0.26, 0.72]
    TooltipArrow: [0.26, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuArrow](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuarrow.md) | @radix-ui/react-context-menu | React | 70.7 | Both can appear only sometimes, have an icon that can draw a picture, and have text. | Only this one has an icon. Only ContextMenuArrow has an icon that can show content, and has an icon in text. Not found in this one: what it is for. |
| [DropdownMenuArrow](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuarrow.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both can appear only sometimes, have an icon that can draw a picture, and have text. | Only this one has an icon. Only DropdownMenuArrow has an icon that can show content, and has an icon in text. Not found in this one: what it is for. |
| [HoverCardArrow](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardarrow.md) | @radix-ui/react-hover-card | React | 65.1 | Both can appear only sometimes, have an icon that can draw a picture, and have text. | Only this one has an icon. Only HoverCardArrow has an icon that can show content, and has an icon in text. Not found in this one: what it is for. |
| [MenuArrow](../rhodist-pilot-primitives/radix-ui-react-menu-menuarrow.md) | @radix-ui/react-menu | React | 54.8 | Both can appear only sometimes, have an icon that can draw a picture, and have text. | Only this one has an icon. Only MenuArrow has an icon that can show content, and has an icon in text. Not found in this one: what it is for. |
| [MenubarArrow](../rhodist-pilot-primitives/radix-ui-react-menubar-menubararrow.md) | @radix-ui/react-menubar | React | 69.8 | Both can appear only sometimes, have an icon that can draw a picture, and have text. | Only this one has an icon. Only MenubarArrow has an icon that can show content, and has an icon in text. Not found in this one: what it is for. |
| [PopoverArrow](../rhodist-pilot-primitives/radix-ui-react-popover-popoverarrow.md) | @radix-ui/react-popover | React | 70.4 | Both can appear only sometimes, have an icon that can draw a picture, and have text. | Only this one has an icon. Only PopoverArrow has an icon that can show content, and has an icon in text. Not found in this one: what it is for. |
| [PopperArrow](../rhodist-pilot-primitives/radix-ui-react-popper-popperarrow.md) | @radix-ui/react-popper | React | 65.5 | Both can appear only sometimes, have an icon that can draw a picture, and have text. | Only this one has an icon. Only PopperArrow has an icon that can show content, and has an icon in text. Not found in this one: what it is for. |
| [TooltipArrow](../rhodist-pilot-primitives/radix-ui-react-tooltip-tooltiparrow.md) | @radix-ui/react-tooltip | React | 68.3 | Both can appear only sometimes, have an icon that can draw a picture, and have text. | Only this one has an icon. Only TooltipArrow has an icon that can show content, and has an icon in text. Not found in this one: what it is for. |
