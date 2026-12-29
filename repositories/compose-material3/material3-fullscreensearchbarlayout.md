---
name: FullScreenSearchBarLayout
repository: compose/material3
source: commonMain/androidx/compose/material3/SearchBar.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 66.73
findings:
  - component description
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - loading state handling
  - locale aware formatting
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# FullScreenSearchBarLayout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FullScreenSearchBarLayout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FullScreenSearchBarLayout"]{1.0000, 0.8000, 0.0000, 0.4286, 0.6750, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: state, predictiveBackState, inputField, modifier, collapsedShape, colors, tonalElevation, shadowElevation, windowInsets, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **File size.** The component is 2088 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: inputField (slot), content (slot). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["FullScreenSearchBarLayout"] --> u0["ExpandedFullScreenSearchBar"]
```

**Components built on FullScreenSearchBarLayout**

- [ExpandedFullScreenSearchBar](material3-expandedfullscreensearchbar.md)

## Similarity

```mermaid
quadrantChart
    title FullScreenSearchBarLayout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FullScreenSearchBarLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    DockedSearchBar: [0.56, 0.71]
    Composite: [0.51, 0.79]
    Field: [0.51, 0.61]
    FloatingOverlay: [0.51, 0.90]
    FormFieldsProvider: [0.51, 0.45]
    NavigationMenuSub: [0.51, 0.61]
    PortalGroup: [0.51, 0.59]
    SelectLabel: [0.51, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DockedSearchBar](material3-dockedsearchbar.md) | material3 | Jetpack Compose | 79.6 | Both can appear elsewhere on the page and show content, and have a separator and room for content. | Not found in this one: what it is for. |
| [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) | @floating-ui/react | React | 84.0 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for. Not found in Composite: what it is for and what it is made of. |
| [Field](../rhodist-pilot-headlessui/headlessui-react-field.md) | @headlessui/react | React | 73.2 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for. Not found in Field: what it is for and what it is made of. |
| [FloatingOverlay](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) | @floating-ui/react | React | 90.4 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for. Not found in FloatingOverlay: what it is for and what it is made of. |
| [FormFieldsProvider](../rhodist-pilot-headlessui/headlessui-react-formfieldsprovider.md) | @headlessui/react | React | 63.8 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for. Not found in FormFieldsProvider: what it is for and what it is made of. |
| [NavigationMenuSub](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenusub.md) | @radix-ui/react-navigation-menu | React | 73.3 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for. Not found in NavigationMenuSub: what it is for and what it is made of. |
| [PortalGroup](../rhodist-pilot-headlessui/headlessui-react-portalgroup.md) | @headlessui/react | React | 71.9 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for. Not found in PortalGroup: what it is for and what it is made of. |
| [SelectLabel](../rhodist-pilot-primitives/radix-ui-react-select-selectlabel.md) | @radix-ui/react-select | React | 67.5 | Both can appear elsewhere on the page and show content. | Not found in this one: what it is for. Not found in SelectLabel: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
