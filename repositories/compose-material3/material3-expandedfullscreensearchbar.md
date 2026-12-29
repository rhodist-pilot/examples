---
name: ExpandedFullScreenSearchBar
repository: compose/material3
source: commonMain/androidx/compose/material3/SearchBar.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 81.9
findings:
  - few runtime dependencies
  - few todos
  - input naming
  - loading state handling
  - locale aware formatting
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ExpandedFullScreenSearchBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ExpandedFullScreenSearchBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ExpandedFullScreenSearchBar"]{1.0000, 0.8333, 1.0000, 0.5477, 0.6750, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Code Quality

- **File size.** The component is 2088 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: inputField (slot), windowInsets (slot), content (slot). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["BasicEdgeToEdgeDialog"] --> c["ExpandedFullScreenSearchBar"]
  p1["FullScreenSearchBarLayout"] --> c
  p2["LaunchedEffect"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ExpandedFullScreenSearchBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ExpandedFullScreenSearchBar: [0.93, 0.50] radius: 8, color: #1a7f37
    Dialog: [0.36, 0.40]
    ExpandedDockedSearchBar: [0.34, 0.50]
    PopoverPanel: [0.34, 0.44]
    DockedSearchBar: [0.31, 0.46]
    FullScreenSearchBarLayout: [0.31, 0.25]
    App · playground-react: [0.27, 0.03]
    App · playground-react: [0.27, 0.03]
    App · playground-react: [0.27, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dialog](../rhodist-pilot-headlessui/headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can react to focus, appear elsewhere on the page and show content, and have room for content. | Only this one has a separator. Only Dialog can appear only sometimes. Not found in either: what it is for. |
| [ExpandedDockedSearchBar](material3-expandeddockedsearchbar.md) | material3 | Jetpack Compose | 81.9 | Both can react to focus, appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [PopoverPanel](../rhodist-pilot-headlessui/headlessui-react-popoverpanel.md) | @headlessui/react | React | 78.1 | Both can react to focus, appear elsewhere on the page and show content. | Only this one has a separator and room for content. Only PopoverPanel can appear only sometimes. Not found in either: what it is for. |
| [DockedSearchBar](material3-dockedsearchbar.md) | material3 | Jetpack Compose | 79.6 | Both can appear elsewhere on the page and show content, and have a separator and room for content. | Only this one can react to focus. Not found in this one: what it is for. |
| [FullScreenSearchBarLayout](material3-fullscreensearchbarlayout.md) | material3 | Jetpack Compose | 66.7 | Both can appear elsewhere on the page and show content, and have a separator and room for content. | Only this one can react to focus. Not found in either: what it is for. |
| [App · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both can react to focus, appear elsewhere on the page and show content, and have room for content. | Only this one has a separator. Only App · playground-react can appear only sometimes, and has a button that can be pressed. Not found in either: what it is for. |
| [App · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both can react to focus, appear elsewhere on the page and show content, and have room for content. | Only this one has a separator. Only App · playground-react can appear only sometimes, and has a button that can be pressed. Not found in either: what it is for. |
| [App · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) | playground-react | React | 53.5 | Both can react to focus, appear elsewhere on the page and show content, and have room for content. | Only this one has a separator. Only App · playground-react can appear only sometimes, and has a button that can be pressed. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
