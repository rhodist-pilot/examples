---
name: ExposedDropdownMenu
repository: compose/material3
source: commonMain/androidx/compose/material3/ExposedDropdownMenu.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 79.89
findings:
  - component description
  - controlled uncontrolled support
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - locale aware formatting
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ExposedDropdownMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ExposedDropdownMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ExposedDropdownMenu"]{1.0000, 0.8469, 0.5714, 0.5477, 0.7500, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Code Quality

- **File size.** The component is 1208 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["DropdownMenuContent"] --> c["ExposedDropdownMenu"]
  p1["OnPlatformWindowBoundsChange"] --> c
  p2["Popup"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ExposedDropdownMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ExposedDropdownMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    CommonContextMenuArea: [0.33, 0.36]
    ContextMenuArea: [0.33, 0.38]
    DropdownMenu: [0.33, 0.40]
    ProvideDefaultPlatformTextContextMenuProviders: [0.33, 0.43]
    ContextMenuColumn: [0.29, 0.36]
    ContextMenuColumnBuilder: [0.29, 0.41]
    DefaultTextContextMenuDropdown: [0.29, 0.39]
    OpenContextMenu: [0.29, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommonContextMenuArea](../compose-foundation/foundation-commoncontextmenuarea.md) | foundation | Jetpack Compose | 71.5 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [ContextMenuArea](../compose-foundation/foundation-compose-foundation-text-contextmenu-android-01a20995-contextmenuarea.md) | foundation | Jetpack Compose | 72.6 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [DropdownMenu](material3-dropdownmenu.md) | material3 | Jetpack Compose | 73.9 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [ProvideDefaultPlatformTextContextMenuProviders](../compose-foundation/foundation-providedefaultplatformtextcontextmenuproviders.md) | foundation | Jetpack Compose | 75.4 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [ContextMenuColumn](../compose-foundation/foundation-contextmenucolumn.md) | foundation | Jetpack Compose | 71.4 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [ContextMenuColumnBuilder](../compose-foundation/foundation-contextmenucolumnbuilder.md) | foundation | Jetpack Compose | 74.8 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [DefaultTextContextMenuDropdown](../compose-foundation/foundation-defaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [OpenContextMenu](../compose-foundation/foundation-opencontextmenu.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
