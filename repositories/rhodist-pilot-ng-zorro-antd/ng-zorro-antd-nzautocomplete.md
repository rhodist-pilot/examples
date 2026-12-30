---
name: NzAutocomplete
repository: rhodist-pilot/ng-zorro-antd
source: components/auto-complete/autocomplete.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 72.2
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzAutocomplete

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzAutocomplete
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzAutocomplete"]{1.0000, 0.8102, 0.0000, 0.6000, 0.5952, 0.9167, 1.0000, 0.8000, 0.3111, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzWidth, nzOverlayClassName, nzOverlayStyle, nzDefaultActiveFirstOption, nzBackfill, nzDropdownMatchSelectWidth, compareWith, nzDataSource, onSelectionChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 40.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzOverlayClassName, nzDefaultActiveFirstOption, nzBackfill, nzDropdownMatchSelectWidth. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-auto-option"] --> c["NzAutocomplete"]
```

## Similarity

```mermaid
quadrantChart
    title NzAutocomplete
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzAutocomplete: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAutocompleteOption: [0.70, 0.57]
    MenuItem · bits-ui: [0.37, 0.51]
    MenuItem · headlessui/vue: [0.33, 0.69]
    MenuItem · fixture/feature-barrel-compound: [0.31, 0.57]
    MenubarTrigger: [0.30, 0.48]
    MenuSubTrigger: [0.30, 0.50]
    InputChip: [0.28, 0.67]
    ChipSelectable: [0.24, 0.79]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzAutocompleteOption](ng-zorro-antd-nzautocompleteoption.md) | ng-zorro-antd | Angular | 76.3 | Both have a menu item that can be selected, be pressed, react to hover and be disabled. | Only this one can appear only sometimes, and has room for content. Not found in this one: what it is for. |
| [MenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menuitem.md) | bits-ui | Svelte | 72.6 | Both have a menu item that can be pressed, react to hover and be disabled, and have room for content in a menu item. | Only this one has a menu item that can be selected. Only MenuItem · bits-ui has a menu item that can respond to keys, take focus and react to focus. Not found in this one: what it is for. |
| [MenuItem · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both have a menu item that can be pressed, react to hover and be disabled. | Only this one can appear only sometimes, has a menu item that can be selected, and has room for content in a menu item. Only MenuItem · @headlessui/vue has a menu item that can take focus, react to focus and show content. Not found in this one: what it is for. |
| [MenuItem · @fixture/feature-barrel-compound](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menuitem.md) | @fixture/feature-barrel-compound | React | 76.2 | Both have a menu item that can be pressed and be disabled, and have room for content in a menu item. | Only this one can appear only sometimes, and has a menu item that can be selected and react to hover. Only MenuItem · @fixture/feature-barrel-compound has a menu item that can take focus and show content. Not found in this one: what it is for. |
| [MenubarTrigger](../rhodist-pilot-bits-ui/bits-ui-menubartrigger.md) | bits-ui | Svelte | 70.7 | Both have a menu item that can be pressed, react to hover and be disabled, and have room for content in a menu item. | Only this one has a menu item that can be selected. Only MenubarTrigger has a menu item that can respond to keys, control another part and open and close. Not found in either: what it is for. |
| [MenuSubTrigger](../rhodist-pilot-bits-ui/bits-ui-menusubtrigger.md) | bits-ui | Svelte | 72.2 | Both have a menu item that can be pressed, react to hover and be disabled, and have room for content in a menu item. | Only this one has a menu item that can be selected. Only MenuSubTrigger has a menu item that can respond to keys, control another part and open and close. Not found in either: what it is for. |
| [InputChip](../compose-material3/material3-inputchip.md) | material3 | Jetpack Compose | 82.4 | Both can be selected, be disabled and be pressed, and have room for content. | Only this one can appear only sometimes, and has a menu item that can react to hover. Not found in either: what it is for. |
| [ChipSelectable](../rhodist-pilot-spark-android/spark-chipselectable.md) | spark | Jetpack Compose | 89.9 | Both can be selected, be disabled, be pressed and appear only sometimes. | Only this one has a menu item that can react to hover. Not found in either: what it is for. |
