---
name: CheckboxGroup
repository: rhodist-pilot/spark-web
source: packages/components/src/checkbox/CheckboxGroup.tsx
framework: React
written or installed: written
owner: none
score: 83.24
findings:
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - no debug output
  - null tolerance
  - pluralization
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CheckboxGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CheckboxGroup"]{1.0000, 1.0000, 0.8929, 0.8750, 0.8000, 0.1667, 0.7500, 0.8819, 0.8000, 0.1500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `CheckboxGroup.stories.tsx:147`: Cannot create components during render
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: ref, className, intent, orientation, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CheckboxGroupContext"] --> c["CheckboxGroup"]
  c --> u0["A11yCheckbox"]
```

**Components built on CheckboxGroup**

- [A11yCheckbox](spark-a11ycheckbox.md)

## Similarity

```mermaid
quadrantChart
    title CheckboxGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxGroup · spark-ui/components: [0.93, 0.50] radius: 8, color: #1a7f37
    WaCheckboxGroup: [0.65, 0.42]
    BadgeGroup: [0.60, 0.42]
    ChipGroup: [0.60, 0.55]
    Dropdown.Group: [0.60, 0.44]
    Combobox.Group: [0.59, 0.45]
    CheckboxGroup · bits-ui: [0.57, 0.23]
    MenuCheckboxGroup: [0.57, 0.22]
    MenuGroup: [0.57, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaCheckboxGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-wacheckboxgroup.md) | @awesome.me/webawesome | Lit | 78.5 | Both are groups. Both have a group that can carry a description, carry a label and show content, and have room for content in a group. | Only WaCheckboxGroup has text that can be hidden and show content. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description. |
| [Dropdown.Group](spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description. |
| [Combobox.Group](spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description. Only Combobox.Group can appear only sometimes. |
| [CheckboxGroup · bits-ui](../rhodist-pilot-bits-ui/bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description. Only CheckboxGroup · bits-ui can appear only sometimes, and has room for content. |
| [MenuCheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-menucheckboxgroup.md) | bits-ui | Svelte | 66.7 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description. Only MenuCheckboxGroup can appear only sometimes, and has room for content. |
| [MenuGroup](../rhodist-pilot-bits-ui/bits-ui-menugroup.md) | bits-ui | Svelte | 64.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has a group that can carry a description. Only MenuGroup can appear only sometimes, and has room for content. |
