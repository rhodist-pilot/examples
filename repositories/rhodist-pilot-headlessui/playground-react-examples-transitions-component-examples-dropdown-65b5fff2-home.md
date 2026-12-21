---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/transitions/component-examples/dropdown.tsx
framework: React
written or installed: written
owner: none
score: 51.48
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - focus management
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{0.9259, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dropdown"] --> c["Home"]
  p1["Transition"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogTrigger: [0.22, 0.86]
    DialogTrigger · radix-ui/react-dialog: [0.22, 0.88]
    PopoverTrigger: [0.22, 0.89]
    MenuList: [0.19, 0.97]
    DialogTrigger · bits-ui: [0.19, 0.75]
    MenuTrigger: [0.19, 0.83]
    DropdownMenuTrigger: [0.18, 0.96]
    LinkPreviewTrigger: [0.18, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only AlertDialogTrigger has a button that can control another part and show content. Not found in this one: what it is for. |
| [DialogTrigger · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 74.5 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only DialogTrigger · @radix-ui/react-dialog has a button that can control another part and show content. Not found in this one: what it is for. |
| [PopoverTrigger](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 74.9 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only PopoverTrigger can appear only sometimes, and has a button that can control another part and show content. Not found in this one: what it is for. |
| [MenuList](../mui-base-ui/base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both can show content, and have a menu that can run in a set direction and carry a label. | Only this one has a menu item that can go somewhere, and has a button that can open a popup and open and close. Only MenuList has a menu that can take focus and show content. Not found in this one: what it is for. |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only DialogTrigger · bits-ui has a button that can control another part, respond to keys and be disabled. Not found in this one: what it is for. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only MenuTrigger has a button that can control another part, respond to keys and be disabled. Not found in either: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 78.9 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only DropdownMenuTrigger has a button that can control another part, respond to keys and be disabled. Not found in this one: what it is for. |
| [LinkPreviewTrigger](../rhodist-pilot-bits-ui/bits-ui-linkpreviewtrigger.md) | bits-ui | Svelte | 65.6 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only LinkPreviewTrigger has a button that can react to hover, control another part and react to focus. Not found in either: what it is for. |
