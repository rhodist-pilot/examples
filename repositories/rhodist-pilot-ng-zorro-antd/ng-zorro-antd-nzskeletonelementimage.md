---
name: NzSkeletonElementImage
repository: rhodist-pilot/ng-zorro-antd
source: components/skeleton/skeleton-element.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 74.39
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzSkeletonElementImage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSkeletonElementImage
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NzSkeletonElementImage"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title NzSkeletonElementImage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSkeletonElementImage: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuArrow: [0.35, 0.44]
    DropdownMenuArrow: [0.35, 0.46]
    HoverCardArrow: [0.35, 0.35]
    MenuArrow: [0.35, 0.17]
    MenubarArrow: [0.35, 0.42]
    PopoverArrow: [0.35, 0.43]
    PopperArrow: [0.35, 0.35]
    TooltipArrow: [0.35, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuArrow](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuarrow.md) | @radix-ui/react-context-menu | React | 70.7 | Both are text. Both have an icon that can draw a picture, and have an icon in text and text. | Only ContextMenuArrow can appear only sometimes, and has an icon that can show content. |
| [DropdownMenuArrow](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuarrow.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are text. Both have an icon that can draw a picture, and have an icon in text and text. | Only DropdownMenuArrow can appear only sometimes, and has an icon that can show content. |
| [HoverCardArrow](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardarrow.md) | @radix-ui/react-hover-card | React | 65.1 | Both are text. Both have an icon that can draw a picture, and have an icon in text and text. | Only HoverCardArrow can appear only sometimes, and has an icon that can show content. |
| [MenuArrow](../rhodist-pilot-primitives/radix-ui-react-menu-menuarrow.md) | @radix-ui/react-menu | React | 54.8 | Both are text. Both have an icon that can draw a picture, and have an icon in text and text. | Only MenuArrow can appear only sometimes, and has an icon that can show content. |
| [MenubarArrow](../rhodist-pilot-primitives/radix-ui-react-menubar-menubararrow.md) | @radix-ui/react-menubar | React | 69.8 | Both are text. Both have an icon that can draw a picture, and have an icon in text and text. | Only MenubarArrow can appear only sometimes, and has an icon that can show content. |
| [PopoverArrow](../rhodist-pilot-primitives/radix-ui-react-popover-popoverarrow.md) | @radix-ui/react-popover | React | 70.4 | Both are text. Both have an icon that can draw a picture, and have an icon in text and text. | Only PopoverArrow can appear only sometimes, and has an icon that can show content. |
| [PopperArrow](../rhodist-pilot-primitives/radix-ui-react-popper-popperarrow.md) | @radix-ui/react-popper | React | 65.5 | Both are text. Both have an icon that can draw a picture, and have an icon in text and text. | Only PopperArrow can appear only sometimes, and has an icon that can show content. |
| [TooltipArrow](../rhodist-pilot-primitives/radix-ui-react-tooltip-tooltiparrow.md) | @radix-ui/react-tooltip | React | 68.3 | Both are text. Both have an icon that can draw a picture, and have an icon in text and text. | Only TooltipArrow can appear only sometimes, and has an icon that can show content. |
