---
name: Tooltip
repository: storybookjs/storybook
source: dist/_browser-chunks/WithTooltip-7X4HQR7L.js
framework: React
written or installed: installed
owner: none
score: 64.91
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - no known vulnerabilities
  - required input defaults
  - simple functions
  - small files
  - ssr compatibility
  - tree shakability
  - typed inputs
very similar components: none
component version: 10.5.4
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Tooltip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tooltip
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Tooltip"]{1.0000, 0.6667, 0.0000, 0.1667, 0.5000, 0.8800, 1.0000, 0.6400, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: placement, hasChrome, children, arrowProps, tooltipRef, color, withArrows. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 17 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 191806 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 31628 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 0.4 KB of code from outside its repository, most of it from @storybook/global. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 55. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1500 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 76 errors. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 76</summary>

  - `WithTooltip-7X4HQR7L.js:83`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:85`: Do not use `new Array(singleArgument)`.
  - `WithTooltip-7X4HQR7L.js:91`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:98`: Do not use `new Array(singleArgument)`.
  - `WithTooltip-7X4HQR7L.js:105`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:123`: Identifier 'React4' is imported but never used.
  - `WithTooltip-7X4HQR7L.js:127`: Variable 'ManagerReferenceNodeContext' is declared but never used. Unused variables should start with a '\_'.
  - `WithTooltip-7X4HQR7L.js:127`: Variable 'ManagerReferenceNodeSetterContext' is declared but never used. Unused variables should start with a '\_'.
  - `WithTooltip-7X4HQR7L.js:186`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:188`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:210`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:248`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:250`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:401`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:440`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:444`: this expression is assigned to itself
  - `WithTooltip-7X4HQR7L.js:450`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:458`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:485`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:516`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:573`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:575`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:610`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:702`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:726`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:732`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:773`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:778`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:798`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:835`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:870`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:928`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:932`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:964`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:990`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:993`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:998`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1016`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1043`: Do not use `new Array(singleArgument)`.
  - `WithTooltip-7X4HQR7L.js:1050`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1053`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1069`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1087`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1095`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1099`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1113`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1117`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1123`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1141`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1148`: Variable 'createPopper' is declared but never used. Unused variables should start with a '\_'.
  - `WithTooltip-7X4HQR7L.js:1151`: Variable 'createPopper2' is declared but never used. Unused variables should start with a '\_'.
  - `WithTooltip-7X4HQR7L.js:1163`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1214`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1219`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1232`: Variable 'import\_warning' is declared but never used. Unused variables should start with a '\_'.
  - `WithTooltip-7X4HQR7L.js:1233`: Identifier 'React5' is imported but never used.
  - `WithTooltip-7X4HQR7L.js:1250`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1291`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1331`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1335`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1339`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1341`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1345`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1364`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1373`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1378`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1383`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1387`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1388`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1393`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1508`: Parameter 'tooltipRef' is declared but never used. Unused parameters should start with a '\_'.
  - `WithTooltip-7X4HQR7L.js:1610`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1616`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1623`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1632`: Expected expression to be used
  - `WithTooltip-7X4HQR7L.js:1636`: Expected expression to be used

  </details>

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'children', 'tooltipRef', 'color', 'withArrows', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: placement, hasChrome, children, arrowProps, tooltipRef, color, withArrows. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: semver 7.8.0 (moderate, GHSA-rfgr-cjwv-66j6, fixed in 7.8.6). _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Arrow"] --> c["Tooltip"]
  p1["Wrapper"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Tooltip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tooltip: [0.93, 0.50] radius: 8, color: #1a7f37
    Announce: [0.55, 0.72]
    ComboboxOptions: [0.55, 0.61]
    ContextMenuPortal: [0.55, 0.55]
    DndContext: [0.55, 0.42]
    DragOverlay: [0.55, 0.47]
    DropdownMenuPortal: [0.55, 0.57]
    EdgeText: [0.55, 0.52]
    HoverCardPortal: [0.55, 0.55]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
