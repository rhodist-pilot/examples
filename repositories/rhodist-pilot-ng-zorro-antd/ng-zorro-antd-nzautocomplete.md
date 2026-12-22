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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzWidth, nzOverlayClassName, nzOverlayStyle, nzDefaultActiveFirstOption, nzBackfill, nzDropdownMatchSelectWidth, compareWith, nzDataSource, onSelectionChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 40559 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: nzOverlayClassName, nzDefaultActiveFirstOption, nzBackfill, nzDropdownMatchSelectWidth. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
