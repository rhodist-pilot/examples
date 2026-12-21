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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 5 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Design Token Compliance

- **Token resolution safety.** 1 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 112.0 KB of code from outside its repository, most of it from tailwind-merge, phosphor-svelte, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
