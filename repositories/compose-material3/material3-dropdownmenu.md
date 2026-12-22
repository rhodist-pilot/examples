---
name: DropdownMenu
repository: compose/material3
source: androidMain/androidx/compose/material3/AndroidMenu.android.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 73.91
findings:
  - component description
  - controlled uncontrolled support
  - few inputs
  - few runtime dependencies
  - input documentation
  - input naming
  - locale aware formatting
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DropdownMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DropdownMenu"]{1.0000, 0.8000, 0.0000, 0.5477, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: expanded, onDismissRequest, modifier, offset, scrollState, properties, shape, containerColor, tonalElevation, shadowElevation, border, content. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["DropdownMenuContent"] --> c["DropdownMenu"]
  p1["Popup"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DropdownMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    CommonContextMenuArea: [0.33, 0.46]
    ContextMenuArea: [0.33, 0.48]
    ExposedDropdownMenu: [0.33, 0.60]
    ProvideDefaultPlatformTextContextMenuProviders: [0.33, 0.53]
    ContextMenuColumn: [0.29, 0.46]
    ContextMenuColumnBuilder: [0.29, 0.51]
    DefaultTextContextMenuDropdown: [0.29, 0.49]
    OpenContextMenu: [0.29, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommonContextMenuArea](../compose-foundation/foundation-commoncontextmenuarea.md) | foundation | Jetpack Compose | 71.5 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [ContextMenuArea](../compose-foundation/foundation-compose-foundation-text-contextmenu-android-01a20995-contextmenuarea.md) | foundation | Jetpack Compose | 72.6 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [ExposedDropdownMenu](material3-exposeddropdownmenu.md) | material3 | Jetpack Compose | 79.9 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [ProvideDefaultPlatformTextContextMenuProviders](../compose-foundation/foundation-providedefaultplatformtextcontextmenuproviders.md) | foundation | Jetpack Compose | 75.4 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [ContextMenuColumn](../compose-foundation/foundation-contextmenucolumn.md) | foundation | Jetpack Compose | 71.4 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [ContextMenuColumnBuilder](../compose-foundation/foundation-contextmenucolumnbuilder.md) | foundation | Jetpack Compose | 74.8 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [DefaultTextContextMenuDropdown](../compose-foundation/foundation-defaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [OpenContextMenu](../compose-foundation/foundation-opencontextmenu.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
