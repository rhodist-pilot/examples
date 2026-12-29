---
name: WaTreeItem
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/tree-item/tree-item.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 79.2
findings:
  - changelog
  - edge case coverage
  - error containment
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - no known vulnerabilities
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaTreeItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaTreeItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaTreeItem"]{1.0000, 1.0000, 0.9444, 0.4048, 0.7400, 0.1667, 0.9000, 0.5000, 0.7500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 175.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 34.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 9.3 KB of code from outside its repository, mostly from @lit/context, @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: role, tabIndex. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: role. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaTreeItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaTreeItem: [0.93, 0.50] radius: 8, color: #1a7f37
    OneTimePasswordField: [0.10, 0.49]
    ChipSelection: [0.09, 0.16]
    MenuItemGroup: [0.09, 0.44]
    DateFieldInput: [0.08, 0.34]
    TimeFieldInput: [0.08, 0.34]
    ComboboxButton: [0.08, 0.54]
    A11yCollapsible: [0.08, 0.18]
    ButtonGroup: [0.08, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [OneTimePasswordField](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfield.md) | @radix-ui/react-one-time-password-field | React | 78.5 | Both can take focus, have a group that can show content, and have room for content in a group. | This one is a tree item and OneTimePasswordField is a group. Only this one has a tree item that can show that it is busy, be disabled and open and close. Only OneTimePasswordField can react to focus and be pressed, and has a group that can react to pasting. |
| [ChipSelection](../rhodist-pilot-spark-android/spark-catalog-chipselection.md) | spark-catalog | Jetpack Compose | 59.0 | Both can open and close, be selected, be disabled and show content. | Only this one has a tree item that can show that it is busy, open and close and take focus. Only ChipSelection has a menu that can open and close, and has an image that can show an image or media and carry a label. Not found in ChipSelection: what it is for. |
| [MenuItemGroup](../react-component-menu/rc-component-menu-menuitemgroup.md) | @rc-component/menu | React | 75.8 | Both have a group that can show content, and have room for content in a group. | Only this one has a tree item that can show that it is busy, be disabled and open and close. Only MenuItemGroup can carry a label and appear only sometimes, and has a group. Not found in MenuItemGroup: what it is for. |
| [DateFieldInput](../rhodist-pilot-bits-ui/bits-ui-datefieldinput.md) | bits-ui | Svelte | 69.8 | Both can be disabled, be hidden and take focus, and have a group that can show content. | This one is a tree item and DateFieldInput is a group. Only this one has a tree item that can show that it is busy, open and close and take focus. Only DateFieldInput has a group that can carry a description, has a text field that can be hidden, and has a checkbox that can be hidden. |
| [TimeFieldInput](../rhodist-pilot-bits-ui/bits-ui-timefieldinput.md) | bits-ui | Svelte | 69.8 | Both can be disabled, be hidden and take focus, and have a group that can show content. | This one is a tree item and TimeFieldInput is a group. Only this one has a tree item that can show that it is busy, open and close and take focus. Only TimeFieldInput has a group that can carry a description, has a text field that can be hidden, and has a checkbox that can be hidden. |
| [ComboboxButton](../rhodist-pilot-headlessui/headlessui-vue-comboboxbutton.md) | @headlessui/vue | Vue | 81.3 | Both can open and close, be disabled, take focus and show content. | Only this one has a tree item that can show that it is busy and be selected, and has a group that can be hidden. Only ComboboxButton can open a popup, control another part and respond to keys. Not found in ComboboxButton: what it is for. |
| [A11yCollapsible](../rhodist-pilot-spark-web/spark-a11ycollapsible.md) | spark | React | 59.7 | Both can show that it is busy, open and close, be disabled and be hidden. | This one is a tree item and A11yCollapsible is a region. Only this one has a tree item that can show that it is busy, be disabled and open and close. Only A11yCollapsible has a button that can control another part, open and close and announce changes. |
| [ButtonGroup](../rhodist-pilot-naive-ui/naive-ui-buttongroup.md) | naive-ui | Vue | 70.0 | Both have a group that can show content, and have room for content in a group. | This one is a tree item and ButtonGroup is a group. Only this one has a tree item that can show that it is busy, be disabled and open and close. |
