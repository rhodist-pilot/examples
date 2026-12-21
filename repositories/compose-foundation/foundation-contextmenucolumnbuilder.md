---
name: ContextMenuColumnBuilder
repository: compose/foundation
source: commonMain/androidx/compose/foundation/contextmenu/ContextMenuUi.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 74.77
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input documentation
  - input naming
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ContextMenuColumnBuilder

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ContextMenuColumnBuilder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["ContextMenuColumnBuilder"]{1.0000, 0.8333, 0.0000, 0.5714, 0.8333, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, colors, contextMenuBuilderBlock. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: contextMenuBuilderBlock (slot). _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ContextMenuColumn"] --> c["ContextMenuColumnBuilder"]
  c --> u0["DefaultTextContextMenuDropdown"]
```

**Components built on ContextMenuColumnBuilder**

- [DefaultTextContextMenuDropdown](foundation-defaulttextcontextmenudropdown.md)

## Similarity

```mermaid
quadrantChart
    title ContextMenuColumnBuilder
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ContextMenuColumnBuilder: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuColumn: [0.31, 0.44]
    DefaultTextContextMenuDropdown: [0.31, 0.48]
    OpenContextMenu: [0.31, 0.48]
    ProvideDefaultTextContextMenuDropdown: [0.31, 0.46]
    SelectViewport: [0.31, 0.42]
    CommonContextMenuArea: [0.29, 0.44]
    ContextMenuArea: [0.29, 0.46]
    DropdownMenu: [0.29, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuColumn](foundation-contextmenucolumn.md) | foundation | Jetpack Compose | 71.4 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [DefaultTextContextMenuDropdown](foundation-defaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [OpenContextMenu](foundation-opencontextmenu.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [ProvideDefaultTextContextMenuDropdown](foundation-providedefaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 72.2 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [SelectViewport](../rhodist-pilot-primitives/radix-ui-react-select-selectviewport.md) | @radix-ui/react-select | React | 70.3 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [CommonContextMenuArea](foundation-commoncontextmenuarea.md) | foundation | Jetpack Compose | 71.5 | Both can scroll, appear elsewhere on the page and show content. | Only CommonContextMenuArea can appear only sometimes. Not found in either: what it is for. |
| [ContextMenuArea](foundation-compose-foundation-text-contextmenu-android-01a20995-contextmenuarea.md) | foundation | Jetpack Compose | 72.6 | Both can scroll, appear elsewhere on the page and show content. | Only ContextMenuArea can appear only sometimes. Not found in either: what it is for. |
| [DropdownMenu](../compose-material3/material3-dropdownmenu.md) | material3 | Jetpack Compose | 73.9 | Both can scroll, appear elsewhere on the page and show content. | Only DropdownMenu can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
