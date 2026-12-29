---
name: DndContext
repository: clauderic/dnd-kit
source: dist/core.esm.js
framework: React
written or installed: installed
author: Claudéric Demers
score: 60.02
findings:
  - component description
  - element access
  - empty state handling
  - error containment
  - few inputs
  - input defaults
  - input documentation
  - loading state handling
  - locale aware formatting
  - no dead code
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - tree shakability
very similar components: none
component version: 6.3.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DndContext

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DndContext
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DndContext"]{1.0000, 0.6292, 0.0000, 0.6667, 0.4500, 1.0000, 0.5714, 0.0750, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id, accessibility, autoScroll, cancelDrop, children, collisionDetection, measuring, modifiers, sensors, onDragAbort, onDragPending, onDragStart, onDragMove, onDragOver, onDragEnd, onDragCancel. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 13 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 64 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 3367 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unused code.** The component contains 4 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 100.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Accessibility"] --> c["DndContext"]
  p1["ActiveDraggableContext.Provider"] --> c
  p2["DndMonitorContext.Provider"] --> c
  p3["HiddenText"] --> c
  p4["InternalContext.Provider"] --> c
  p5["LiveRegion"] --> c
  p6["PublicContext.Provider"] --> c
  p7["RestoreFocus"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DndContext
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DndContext: [0.93, 0.50] radius: 8, color: #1a7f37
    Announce: [0.55, 0.80]
    ComboboxOptions: [0.55, 0.69]
    ContextMenuPortal: [0.55, 0.64]
    DragOverlay: [0.55, 0.55]
    DropdownMenuPortal: [0.55, 0.66]
    EdgeText: [0.55, 0.61]
    HoverCardPortal: [0.55, 0.63]
    MenubarPortal: [0.55, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-react-comboboxoptions.md) | @headlessui/react | React | 71.6 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [ContextMenuPortal](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuportal.md) | @radix-ui/react-context-menu | React | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DragOverlay](dnd-kit-core-dragoverlay.md) | @dnd-kit/core | React | 63.2 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DropdownMenuPortal](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuportal.md) | @radix-ui/react-dropdown-menu | React | 69.4 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) | @xyflow/react | React | 66.4 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [HoverCardPortal](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardportal.md) | @radix-ui/react-hover-card | React | 67.9 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [MenubarPortal](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarportal.md) | @radix-ui/react-menubar | React | 67.3 | Both can appear elsewhere on the page, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
