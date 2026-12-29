---
name: TopSearchBar
repository: compose/material3
source: commonMain/androidx/compose/material3/SearchBar.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 79.64
findings:
  - component description
  - few runtime dependencies
  - few todos
  - form integration
  - input defaults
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

# TopSearchBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TopSearchBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TopSearchBar"]{1.0000, 1.0000, 0.8095, 0.5714, 0.5477, 0.6750, 1.0000, 0.0000, 0.7500, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Code Quality

- **File size.** The component is 2088 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: inputField (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TopSearchBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TopSearchBar: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuInput: [0.34, 0.62]
    FilterDropdownInput: [0.34, 0.35]
    App: [0.17, 0.03]
    Home · playground-react: [0.16, 0.03]
    Home · playground-react: [0.16, 0.03]
    Home · playground-react: [0.16, 0.03]
    ColorPicker: [0.16, 0.14]
    Home · playground-react: [0.14, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuInput](../mui-base-ui/base-ui-react-menuinput.md) | @base-ui/react | React | 86.6 | Both are search fields. Both can show content, and have a search field that can change a value and hold a value. | Only this one can appear elsewhere on the page, has a search field that can show content, and has room for content in a search field. Only MenuInput has a search field that can track an active item, control another part and be disabled. |
| [FilterDropdownInput](../mui-base-ui/base-ui-react-filterdropdowninput.md) | @base-ui/react | React | 70.5 | Both are search fields. Both have a search field that can change a value and hold a value. | Only this one can appear elsewhere on the page, has a search field that can show content, and has room for content in a search field. Only FilterDropdownInput has a search field that can track an active item, control another part and be disabled. |
| [App](../rhodist-pilot-headlessui/playground-react-transitions-full-page-examples-layout-with-sidebar-07624f9d-app.md) | playground-react | React | 51.4 | Both are search fields. Both can show content, and have a search field. | Only this one has a search field that can show content, change a value and hold a value. Only App has a search field that can show a hint, has a button that can carry a label, and has an image that can show an image or media. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) | playground-react | React | 43.3 | Both can appear elsewhere on the page, hold a value, change a value and show content. | Only this one has a search field that can show content, and has room for content in a search field. Only Home · playground-react can be read-only and be hidden, and has text that can show content. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md) | playground-react | React | 43.3 | Both can appear elsewhere on the page, hold a value, change a value and show content. | Only this one has a search field that can show content, and has room for content in a search field. Only Home · playground-react can be read-only and be hidden, and has text that can show content. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) | playground-react | React | 43.3 | Both can appear elsewhere on the page, hold a value, change a value and show content. | Only this one has a search field that can show content, and has room for content in a search field. Only Home · playground-react can be read-only and be hidden, and has text that can show content. Not found in Home · playground-react: what it is for. |
| [ColorPicker](../rhodist-pilot-naive-ui/naive-ui-colorpicker.md) | naive-ui | Vue | 57.8 | Both can appear elsewhere on the page, hold a value and show content. | Only this one has a search field that can change a value. Only ColorPicker can be pressed and appear only sometimes. Not found in ColorPicker: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md) | playground-react | React | 43.2 | Both can appear elsewhere on the page, hold a value, change a value and show content. | Only this one has a search field that can show content, and has room for content in a search field. Only Home · playground-react can be read-only, has an image that can show an image or media, and has text that can show content. Not found in Home · playground-react: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
