---
name: NzAutocompleteOption
repository: rhodist-pilot/ng-zorro-antd
source: components/auto-complete/autocomplete-option.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 76.28
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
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

# NzAutocompleteOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzAutocompleteOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzAutocompleteOption"]{1.0000, 1.0000, 0.8222, 0.0000, 0.6000, 0.5952, 0.9167, 1.0000, 0.3000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzValue, nzLabel, nzDisabled, onSelectionChange, onMouseEntered. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzDisabled. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzAutocompleteOption"] --> u0["NzAutocomplete"]
```

**Components built on NzAutocompleteOption**

- [NzAutocomplete](ng-zorro-antd-nzautocomplete.md)

## Similarity

```mermaid
quadrantChart
    title NzAutocompleteOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzAutocompleteOption: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAutocomplete: [0.70, 0.43]
    MenuItem · headlessui/vue: [0.50, 0.62]
    MenuItem · bits-ui: [0.49, 0.44]
    MenuItem · fixture/feature-barrel-compound: [0.49, 0.50]
    ContextMenuItem: [0.33, 0.41]
    ContextMenuSubTrigger: [0.33, 0.41]
    DropdownMenuItem: [0.33, 0.43]
    DropdownMenuSubTrigger: [0.33, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) | ng-zorro-antd | Angular | 72.2 | Both have a menu item that can be selected, be pressed, react to hover and be disabled. | Only NzAutocomplete can appear only sometimes, and has room for content. Not found in NzAutocomplete: what it is for. |
| [MenuItem · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both are menu items. Both have a menu item that can be pressed, react to hover and be disabled. | Only this one has a menu item that can be selected, and has room for content in a menu item. Only MenuItem · @headlessui/vue has a menu item that can take focus, react to focus and show content. |
| [MenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-menuitem.md) | bits-ui | Svelte | 72.6 | Both are menu items. Both have a menu item that can be pressed, react to hover and be disabled, and have room for content in a menu item. | Only this one has a menu item that can be selected. Only MenuItem · bits-ui has a menu item that can respond to keys, take focus and react to focus. |
| [MenuItem · @fixture/feature-barrel-compound](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menuitem.md) | @fixture/feature-barrel-compound | React | 76.2 | Both are menu items. Both have a menu item that can be pressed and be disabled, and have room for content in a menu item. | Only this one has a menu item that can be selected and react to hover. Only MenuItem · @fixture/feature-barrel-compound has a menu item that can take focus and show content. |
| [ContextMenuItem](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuitem.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both can be pressed, and have a menu item that can react to hover and be disabled. | Only this one has a menu item that can be selected and be pressed, and has room for content in a menu item. Only ContextMenuItem has a menu item that can react to focus and show content, and has text that can react to focus. |
| [ContextMenuSubTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenusubtrigger.md) | @radix-ui/react-context-menu | React | 70.7 | Both are menu items. Both can be pressed, and have a menu item that can react to hover and be disabled. | Only this one has a menu item that can be selected and be pressed, and has room for content in a menu item. Only ContextMenuSubTrigger has a menu item that can react to focus and show content, and has text that can react to focus. |
| [DropdownMenuItem](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuitem.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both can be pressed, and have a menu item that can react to hover and be disabled. | Only this one has a menu item that can be selected and be pressed, and has room for content in a menu item. Only DropdownMenuItem has a menu item that can react to focus and show content, and has text that can react to focus. |
| [DropdownMenuSubTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenusubtrigger.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are menu items. Both can be pressed, and have a menu item that can react to hover and be disabled. | Only this one has a menu item that can be selected and be pressed, and has room for content in a menu item. Only DropdownMenuSubTrigger has a menu item that can react to focus and show content, and has text that can react to focus. |
