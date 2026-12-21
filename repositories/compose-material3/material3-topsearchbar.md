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
rhodist version: source-42e1f44fabbe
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

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **File size.** The component is 2088 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: inputField (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
