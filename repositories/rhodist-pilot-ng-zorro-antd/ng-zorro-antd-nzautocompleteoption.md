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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzValue, nzLabel, nzDisabled, onSelectionChange, onMouseEntered. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzDisabled. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
