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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: state, predictiveBackState, inputField, modifier, collapsedShape, colors, tonalElevation, shadowElevation, windowInsets, content. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **File size.** The component is 2088 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: inputField (slot), content (slot). _Effort: large._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
