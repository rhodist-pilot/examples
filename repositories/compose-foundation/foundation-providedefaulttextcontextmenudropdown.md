---
name: ProvideDefaultTextContextMenuDropdown
repository: compose/foundation
source: androidMain/androidx/compose/foundation/text/contextmenu/internal/DefaultTextContextMenuDropdownProvider.android.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 72.17
findings:
  - component description
  - element access
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - style overrides
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ProvideDefaultTextContextMenuDropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProvideDefaultTextContextMenuDropdown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["ProvideDefaultTextContextMenuDropdown"]{1.0000, 0.6000, 0.0000, 0.5714, 0.9667, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["OpenContextMenu"] --> c["ProvideDefaultTextContextMenuDropdown"]
  p1["ProvideBasicTextContextMenu"] --> c
  c --> u0["ProvideDefaultPlatformTextContextMenuProviders"]
```

**Components built on ProvideDefaultTextContextMenuDropdown**

- [ProvideDefaultPlatformTextContextMenuProviders](foundation-providedefaultplatformtextcontextmenuproviders.md)

## Similarity

```mermaid
quadrantChart
    title ProvideDefaultTextContextMenuDropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProvideDefaultTextContextMenuDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    CommonContextMenuArea: [0.34, 0.49]
    ContextMenuArea: [0.34, 0.51]
    ProvideDefaultPlatformTextContextMenuProviders: [0.34, 0.55]
    ContextMenuColumn: [0.31, 0.49]
    ContextMenuColumnBuilder: [0.31, 0.54]
    DefaultTextContextMenuDropdown: [0.31, 0.52]
    OpenContextMenu: [0.31, 0.52]
    SelectViewport: [0.31, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommonContextMenuArea](foundation-commoncontextmenuarea.md) | foundation | Jetpack Compose | 71.5 | Both can scroll, appear elsewhere on the page and show content, and have room for content. | Only CommonContextMenuArea can appear only sometimes. Not found in either: what it is for. |
| [ContextMenuArea](foundation-compose-foundation-text-contextmenu-android-01a20995-contextmenuarea.md) | foundation | Jetpack Compose | 72.6 | Both can scroll, appear elsewhere on the page and show content, and have room for content. | Only ContextMenuArea can appear only sometimes. Not found in either: what it is for. |
| [ProvideDefaultPlatformTextContextMenuProviders](foundation-providedefaultplatformtextcontextmenuproviders.md) | foundation | Jetpack Compose | 75.4 | Both can scroll, appear elsewhere on the page and show content, and have room for content. | Only ProvideDefaultPlatformTextContextMenuProviders can appear only sometimes. Not found in either: what it is for. |
| [ContextMenuColumn](foundation-contextmenucolumn.md) | foundation | Jetpack Compose | 71.4 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [ContextMenuColumnBuilder](foundation-contextmenucolumnbuilder.md) | foundation | Jetpack Compose | 74.8 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [DefaultTextContextMenuDropdown](foundation-defaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [OpenContextMenu](foundation-opencontextmenu.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |
| [SelectViewport](../rhodist-pilot-primitives/radix-ui-react-select-selectviewport.md) | @radix-ui/react-select | React | 71.1 | Both can scroll, appear elsewhere on the page and show content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
