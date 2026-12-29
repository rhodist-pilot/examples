---
name: Follower
repository: vueuc
source: es/binder/src/Follower.js
framework: Vue
written or installed: installed
author: 07akioni
score: 68.2
findings:
  - component description
  - composed content
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
  - style overrides
very similar components: none
component version: 0.4.66
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Follower

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Follower
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Follower"]{1.0000, 0.8792, 0.0000, 0.7143, 0.8583, 1.0000, 0.0000, 0.3500, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: show, enabled, placement, syncTrigger, to, flip, internalShift, x, y, width, minWidth, containerClass, teleportDisabled, zindexable, zIndex, overlap. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 23.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 22.0 KB of code from outside its repository, mostly from css-render, vdirs, vooks. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["LazyTeleport"] --> c["Follower"]
  c --> u0["AutoComplete"]
  c --> u1["Cascader"]
  c --> u2["ColorPicker"]
  c --> u3["DatePicker"]
  c --> u4["DropdownOption"]
  c --> u5["Mention"]
  c --> u6["PanelHeader"]
  c --> u7["PopoverBody"]
  c --> u8["Select"]
  c --> u9["Slider"]
  c --> u10["2 more"]
```

**Components built on Follower**

- [AutoComplete](../rhodist-pilot-naive-ui/naive-ui-autocomplete.md)
- [Cascader](../rhodist-pilot-naive-ui/naive-ui-cascader.md)
- [ColorPicker](../rhodist-pilot-naive-ui/naive-ui-colorpicker.md)
- [DatePicker](../rhodist-pilot-naive-ui/naive-ui-datepicker.md)
- [DropdownOption](../rhodist-pilot-naive-ui/naive-ui-dropdownoption.md)
- [Mention](../rhodist-pilot-naive-ui/naive-ui-mention.md)
- [PanelHeader](../rhodist-pilot-naive-ui/naive-ui-panelheader.md)
- [PopoverBody](../rhodist-pilot-naive-ui/naive-ui-popoverbody.md)
- [Select](../rhodist-pilot-naive-ui/naive-ui-select.md)
- [Slider](../rhodist-pilot-naive-ui/naive-ui-slider.md)

<details>
<summary>2 more</summary>

- [TimePicker](../rhodist-pilot-naive-ui/naive-ui-timepicker.md)
- [TreeSelect](../rhodist-pilot-naive-ui/naive-ui-treeselect.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Follower
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Follower: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogPortal: [0.55, 0.54]
    Announce: [0.55, 0.67]
    ComboboxOptions: [0.55, 0.56]
    ContextMenuPortal: [0.55, 0.50]
    CursorHandle: [0.55, 0.61]
    DialogPortal: [0.55, 0.55]
    DndContext: [0.55, 0.36]
    DragOverlay: [0.55, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Announce: what it is for. |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-react-comboboxoptions.md) | @headlessui/react | React | 71.6 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in ComboboxOptions: what it is for. |
| [ContextMenuPortal](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuportal.md) | @radix-ui/react-context-menu | React | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in ContextMenuPortal: what it is for. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DialogPortal](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) | @dnd-kit/core | React | 60.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in DndContext: what it is for. |
| [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) | @dnd-kit/core | React | 63.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in DragOverlay: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
