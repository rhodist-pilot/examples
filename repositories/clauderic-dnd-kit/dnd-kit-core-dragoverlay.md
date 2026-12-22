---
name: DragOverlay
repository: clauderic/dnd-kit
source: dist/core.esm.js
framework: React
written or installed: installed
author: Claudéric Demers
score: 63.16
findings:
  - component description
  - element access
  - error containment
  - input documentation
  - loading state handling
  - locale aware formatting
  - no dead code
  - required input defaults
  - simple functions
  - small files
  - ssr compatibility
  - tree shakability
  - typed inputs
very similar components: none
component version: 6.3.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DragOverlay

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DragOverlay
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DragOverlay"]{1.0000, 0.5000, 0.0000, 0.6667, 0.4500, 1.0000, 0.6667, 0.4000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: adjustScale, children, dropAnimation, style, transition, modifiers, wrapperElement, className, zIndex. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'children', 'dropAnimation', 'style', 'transition', 'modifiers', 'className', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 64. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 3367 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Dead code.** Remove the 4 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: adjustScale, children, dropAnimation, style, transition, modifiers, wrapperElement, className, zIndex. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 100104 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 13707 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ActiveDraggableContext.Provider"] --> c["DragOverlay"]
  p1["AnimationManager"] --> c
  p2["InternalContext.Provider"] --> c
  p3["NullifiedContextProvider"] --> c
  p4["PositionedOverlay"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DragOverlay
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DragOverlay: [0.93, 0.50] radius: 8, color: #1a7f37
    Announce: [0.55, 0.75]
    ComboboxOptions: [0.55, 0.64]
    ContextMenuPortal: [0.55, 0.58]
    DndContext: [0.55, 0.45]
    DropdownMenuPortal: [0.55, 0.60]
    EdgeText: [0.55, 0.55]
    HoverCardPortal: [0.55, 0.58]
    MenubarPortal: [0.55, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-react-comboboxoptions.md) | @headlessui/react | React | 71.6 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [ContextMenuPortal](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuportal.md) | @radix-ui/react-context-menu | React | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DndContext](dnd-kit-core-dndcontext.md) | @dnd-kit/core | React | 60.0 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DropdownMenuPortal](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuportal.md) | @radix-ui/react-dropdown-menu | React | 69.4 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) | @xyflow/react | React | 66.4 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [HoverCardPortal](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardportal.md) | @radix-ui/react-hover-card | React | 67.9 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [MenubarPortal](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarportal.md) | @radix-ui/react-menubar | React | 67.3 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
