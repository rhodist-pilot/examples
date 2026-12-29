---
name: NavigationMenuList
repository: mui/base-ui
source: navigation-menu/list/NavigationMenuList.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.49
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NavigationMenuList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["NavigationMenuList"]{1.0000, 0.8000, 0.5714, 0.8572, 0.8417, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 82.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 17.9 KB of code from outside its repository, mostly from use-sync-external-store, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
    ScrollingList.Items: [0.61, 0.48]
    NavigationMenuList · radix-ui/react-navigation-menu: [0.31, 0.27]
    Legend: [0.31, 0.39]
    Accordion: [0.30, 0.36]
    Calendar: [0.30, 0.31]
    RangeCalendar: [0.30, 0.32]
    List: [0.30, 0.35]
    NavigationMenuList · bits-ui: [0.29, 0.23]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ScrollingList.Items](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-items.md) | @spark-ui/components | React | 79.3 | Both have a list that can respond to keys and show content. | Only this one can appear only sometimes. Only ScrollingList.Items has room for content in a list. Not found in this one: what it is for. |
| [NavigationMenuList · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenulist.md) | @radix-ui/react-navigation-menu | React | 66.9 | Both can appear only sometimes, and have a list that can show content. | Only this one has a list that can respond to keys. Only NavigationMenuList · @radix-ui/react-navigation-menu can appear elsewhere on the page. Not found in either: what it is for. |
| [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) | @vendor/chart-kit | React | 73.9 | Both have a list that can show content. | Only this one can appear only sometimes, and has a list that can respond to keys. Not found in this one: what it is for. |
| [Accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordion.md) | @radix-ui/react-accordion | React | 72.0 | Both can respond to keys, appear only sometimes and show content. | Not found in either: what it is for. |
| [Calendar](../rhodist-pilot-bits-ui/bits-ui-calendar.md) | bits-ui | Svelte | 69.0 | Both can respond to keys, appear only sometimes and show content. | Only Calendar has room for content. Not found in either: what it is for. |
| [RangeCalendar](../rhodist-pilot-bits-ui/bits-ui-rangecalendar.md) | bits-ui | Svelte | 69.5 | Both can respond to keys, appear only sometimes and show content. | Only RangeCalendar has room for content. Not found in either: what it is for. |
| [List](../rhodist-pilot-naive-ui/naive-ui-list.md) | naive-ui | Vue | 71.4 | Both can appear only sometimes, and have a list that can show content. | Only this one has a list that can respond to keys. Only List has room for content in a list. Not found in this one: what it is for. |
| [NavigationMenuList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenulist.md) | bits-ui | Svelte | 64.2 | Both can appear only sometimes, and have a list that can show content. | Only this one has a list that can respond to keys. Only NavigationMenuList · bits-ui has room for content in a list and room for content. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
