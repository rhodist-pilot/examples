---
name: ModalBottomSheet
repository: compose/material3
source: commonMain/androidx/compose/material3/ModalBottomSheet.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 81.18
findings:
  - component description
  - controlled uncontrolled support
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - input naming
  - loading state handling
  - locale aware formatting
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ModalBottomSheet

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ModalBottomSheet
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ModalBottomSheet"]{1.0000, 1.0000, 0.7643, 0.5714, 0.5477, 0.9256, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: dragHandle (slot), contentWindowInsets (slot), content (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 448 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["LaunchedEffect"] --> c["ModalBottomSheet"]
  p1["ModalBottomSheetContent"] --> c
  p2["ModalBottomSheetDialog"] --> c
  p3["Scrim"] --> c
  p4["SideEffect"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ModalBottomSheet
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ModalBottomSheet: [0.93, 0.50] radius: 8, color: #1a7f37
    Announce: [0.55, 0.45]
    ComboboxOptions: [0.55, 0.34]
    ContextMenuPortal: [0.55, 0.28]
    DndContext: [0.55, 0.15]
    DragOverlay: [0.55, 0.20]
    DropdownMenuPortal: [0.55, 0.30]
    EdgeText: [0.55, 0.25]
    HoverCardPortal: [0.55, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-react-comboboxoptions.md) | @headlessui/react | React | 71.6 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [ContextMenuPortal](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuportal.md) | @radix-ui/react-context-menu | React | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) | @dnd-kit/core | React | 60.0 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) | @dnd-kit/core | React | 63.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DropdownMenuPortal](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuportal.md) | @radix-ui/react-dropdown-menu | React | 69.4 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) | @xyflow/react | React | 66.4 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [HoverCardPortal](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardportal.md) | @radix-ui/react-hover-card | React | 67.9 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
