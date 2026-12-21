---
name: NavigationMenuList
repository: mui/base-ui
source: navigation-menu/list/NavigationMenuList.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.39
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NavigationMenuList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["NavigationMenuList"]{1.0000, 0.8000, 0.5714, 0.8572, 0.8417, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 82442 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11191 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 17.9 KB of code from outside its repository, most of it from use-sync-external-store, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeRoot"] --> c["NavigationMenuList"]
  p1["NavigationMenuDismissContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuList · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollingList.Items: [0.61, 0.50]
    NavigationMenuList · radix-ui/react-navigation-menu: [0.31, 0.28]
    Legend: [0.31, 0.41]
    Accordion: [0.30, 0.38]
    Calendar: [0.30, 0.33]
    RangeCalendar: [0.30, 0.33]
    List: [0.30, 0.37]
    NavigationMenuList · bits-ui: [0.29, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ScrollingList.Items](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-items.md) | @spark-ui/components | React | 79.3 | Both have a list that can respond to keys and show content. | Only this one can appear only sometimes. Only ScrollingList.Items has room for content in a list. Not found in this one: what it is for. |
| [NavigationMenuList · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenulist.md) | @radix-ui/react-navigation-menu | React | 66.0 | Both can appear only sometimes, and have a list that can show content. | Only this one has a list that can respond to keys. Only NavigationMenuList · @radix-ui/react-navigation-menu can appear elsewhere on the page. Not found in either: what it is for. |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both have a list that can show content. | Only this one can appear only sometimes, and has a list that can respond to keys. Not found in this one: what it is for. |
| [Accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordion.md) | @radix-ui/react-accordion | React | 72.0 | Both can respond to keys, appear only sometimes and show content. | Not found in either: what it is for. |
| [Calendar](../rhodist-pilot-bits-ui/bits-ui-calendar.md) | bits-ui | Svelte | 69.0 | Both can respond to keys, appear only sometimes and show content. | Only Calendar has room for content. Not found in either: what it is for. |
| [RangeCalendar](../rhodist-pilot-bits-ui/bits-ui-rangecalendar.md) | bits-ui | Svelte | 69.5 | Both can respond to keys, appear only sometimes and show content. | Only RangeCalendar has room for content. Not found in either: what it is for. |
| [List](../rhodist-pilot-naive-ui/naive-ui-list.md) | naive-ui | Vue | 71.4 | Both can appear only sometimes, and have a list that can show content. | Only this one has a list that can respond to keys. Only List has room for content in a list. Not found in this one: what it is for. |
| [NavigationMenuList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both can appear only sometimes, and have a list that can show content. | Only this one has a list that can respond to keys. Only NavigationMenuList · bits-ui has room for content in a list and room for content. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
