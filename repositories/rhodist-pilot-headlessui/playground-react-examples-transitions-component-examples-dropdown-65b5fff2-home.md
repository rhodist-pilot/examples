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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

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
    DialogTrigger · radix-ui/react-dialog: [0.22, 0.91]
    PopoverTrigger: [0.22, 0.91]
    MenuList: [0.19, 0.97]
    DialogTrigger · bits-ui: [0.19, 0.75]
    MenuTrigger: [0.19, 0.83]
    DropdownMenuTrigger: [0.18, 0.97]
    LinkPreviewTrigger: [0.18, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only AlertDialogTrigger has a button that can control another part and show content. Not found in this one: what it is for. |
| [DialogTrigger · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 75.9 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only DialogTrigger · @radix-ui/react-dialog has a button that can control another part and show content. Not found in this one: what it is for. |
| [PopoverTrigger](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 76.2 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only PopoverTrigger can appear only sometimes, and has a button that can control another part and show content. Not found in this one: what it is for. |
| [MenuList](../mui-base-ui/base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both can show content, and have a menu that can run in a set direction and carry a label. | Only this one has a menu item that can go somewhere, and has a button that can open a popup and open and close. Only MenuList has a menu that can take focus and show content. Not found in this one: what it is for. |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only DialogTrigger · bits-ui has a button that can control another part, respond to keys and be disabled. Not found in this one: what it is for. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only MenuTrigger has a button that can control another part, respond to keys and be disabled. Not found in either: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only DropdownMenuTrigger has a button that can control another part, respond to keys and be disabled. Not found in this one: what it is for. |
| [LinkPreviewTrigger](../rhodist-pilot-bits-ui/bits-ui-linkpreviewtrigger.md) | bits-ui | Svelte | 65.6 | Both have a button that can open a popup, open and close and be pressed. | Only this one has a menu item that can go somewhere, and has a menu that can run in a set direction and carry a label. Only LinkPreviewTrigger has a button that can react to hover, control another part and react to focus. Not found in either: what it is for. |
