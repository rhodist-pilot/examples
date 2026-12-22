---
name: ContextMenuColumn
repository: compose/foundation
source: commonMain/androidx/compose/foundation/contextmenu/ContextMenuUi.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 71.43
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input documentation
  - input naming
  - rtl layout awareness
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ContextMenuColumn

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ContextMenuColumn
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Composition & Integration"], a8["Security"]
  curve c["ContextMenuColumn"]{1.0000, 0.8333, 0.0000, 0.5714, 0.8333, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: colors, modifier, content. _Effort: small._

#### Internationalization

- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["ContextMenuColumn"] --> u0["ContextMenuColumnBuilder"]
```

**Components built on ContextMenuColumn**

- [ContextMenuColumnBuilder](foundation-contextmenucolumnbuilder.md)

## Similarity

```mermaid
quadrantChart
    title ContextMenuColumn
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ContextMenuColumn: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuColumnBuilder: [0.31, 0.56]
    DefaultTextContextMenuDropdown: [0.31, 0.53]
    OpenContextMenu: [0.31, 0.53]
    ProvideDefaultTextContextMenuDropdown: [0.31, 0.51]
    SelectViewport: [0.31, 0.49]
    CommonContextMenuArea: [0.29, 0.50]
    ContextMenuArea: [0.29, 0.52]
    DropdownMenu: [0.29, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuColumnBuilder](foundation-contextmenucolumnbuilder.md) | foundation | Jetpack Compose | 74.8 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [DefaultTextContextMenuDropdown](foundation-defaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [OpenContextMenu](foundation-opencontextmenu.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [ProvideDefaultTextContextMenuDropdown](foundation-providedefaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 72.2 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [SelectViewport](../rhodist-pilot-primitives/radix-ui-react-select-selectviewport.md) | @radix-ui/react-select | React | 71.1 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [CommonContextMenuArea](foundation-commoncontextmenuarea.md) | foundation | Jetpack Compose | 71.5 | Both can scroll, appear elsewhere on the page and show content. | Only CommonContextMenuArea can appear only sometimes. Not found in either: what it is for. |
| [ContextMenuArea](foundation-compose-foundation-text-contextmenu-android-01a20995-contextmenuarea.md) | foundation | Jetpack Compose | 72.6 | Both can scroll, appear elsewhere on the page and show content. | Only ContextMenuArea can appear only sometimes. Not found in either: what it is for. |
| [DropdownMenu](../compose-material3/material3-dropdownmenu.md) | material3 | Jetpack Compose | 73.9 | Both can scroll, appear elsewhere on the page and show content. | Only DropdownMenu can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
