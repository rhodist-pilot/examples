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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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
