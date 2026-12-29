---
name: MenuItemGroup
repository: react-component/menu
source: es/MenuItemGroup.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, hualei5280@gmail.com
score: 75.75
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - tree shakability
very similar components: none
component version: 1.6.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuItemGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuItemGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuItemGroup"]{1.0000, 1.0000, 0.7500, 0.0000, 0.5238, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: title, children, eventKey, warnKey, style, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 28.5 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `MenuItemGroup.js:1`: '\_extends' is a function.
  - `MenuItemGroup.js:12`: Variable 'eventKey' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["InternalMenuItemGroup"] --> c["MenuItemGroup"]
```

## Similarity

```mermaid
quadrantChart
    title MenuItemGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuItemGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup: [0.52, 0.35]
    Combobox.Group: [0.52, 0.57]
    CommandGroupItems: [0.52, 0.31]
    MenuCheckboxGroup: [0.52, 0.35]
    MenuGroup: [0.52, 0.31]
    SelectGroup: [0.52, 0.31]
    BadgeGroup: [0.46, 0.55]
    ChipGroup: [0.46, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both can carry a label, have a group that can show content, and have room for content in a group. | Not found in this one: what it is for. |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both can carry a label, have a group that can show content, and have room for content in a group. | Not found in this one: what it is for. |
| [CommandGroupItems](../rhodist-pilot-bits-ui/bits-ui-commandgroupitems.md) | bits-ui | Svelte | 64.5 | Both can carry a label, have a group that can show content, and have room for content in a group. | Not found in either: what it is for. |
| [MenuCheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-menucheckboxgroup.md) | bits-ui | Svelte | 66.7 | Both can carry a label, have a group that can show content, and have room for content in a group. | Not found in this one: what it is for. |
| [MenuGroup](../rhodist-pilot-bits-ui/bits-ui-menugroup.md) | bits-ui | Svelte | 64.5 | Both can carry a label, have a group that can show content, and have room for content in a group. | Not found in this one: what it is for. |
| [SelectGroup](../rhodist-pilot-bits-ui/bits-ui-selectgroup.md) | bits-ui | Svelte | 64.5 | Both can carry a label, have a group that can show content, and have room for content in a group. | Not found in this one: what it is for. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both can carry a label, have a group that can show content, and have room for content in a group. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both can carry a label, have a group that can show content, and have room for content in a group. | Only this one can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
