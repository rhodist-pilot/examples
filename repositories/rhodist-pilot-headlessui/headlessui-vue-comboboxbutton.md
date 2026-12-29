---
name: ComboboxButton
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/combobox/combobox.ts
framework: Vue
written or installed: written
owner: none
score: 81.35
findings:
  - component description
  - edge case coverage
  - few todos
  - input documentation
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComboboxButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComboboxButton"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7800, 1.0000, 0.5333, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **Complexity.** One function has 77 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1244 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 65.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 9.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 30.4 KB of code from outside its repository, mostly from @tanstack/virtual-core, @tanstack/vue-virtual. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ComboboxButton"] --> u0["ComboboxCountries"]
  c --> u1["ComboboxOpenOnFocus"]
  c --> u2["ComboboxVirtualWithEmptyStates"]
  c --> u3["ComboboxWithPureTailwind"]
  c --> u4["MultiSelect"]
  c --> u5["VirtualExample"]
```

**Components built on ComboboxButton**

- [ComboboxCountries](playground-vue-comboboxcountries.md)
- [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md)
- [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md)
- [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md)
- [MultiSelect](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md)
- [VirtualExample](playground-vue-virtualexample.md)

## Similarity

```mermaid
quadrantChart
    title ComboboxButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxButton: [0.93, 0.50] radius: 8, color: #1a7f37
    WaDetails: [0.31, 0.45]
    DialogTrigger: [0.31, 0.25]
    DropdownMenuTrigger: [0.31, 0.47]
    MenuTrigger: [0.31, 0.33]
    WaAccordionItem: [0.31, 0.43]
    ListboxButton: [0.27, 0.54]
    DatePickerTrigger: [0.26, 0.19]
    DateRangePickerTrigger: [0.26, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaDetails](../rhodist-pilot-webawesome/awesome-me-webawesome-wadetails.md) | @awesome.me/webawesome | Lit | 78.1 | Both can open and close, control another part, respond to keys and be disabled. | Only this one can open a popup. Only WaDetails has a region in a group, a button in a group and room for content in a region. Not found in this one: what it is for. |
| [DialogTrigger](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus and carry a label. Only DialogTrigger can appear only sometimes, and has room for content in a button. Not found in this one: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus and carry a label. Only DropdownMenuTrigger can appear only sometimes. Not found in this one: what it is for. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus and carry a label. Only MenuTrigger can appear only sometimes, and has room for content in a button. Not found in either: what it is for. |
| [WaAccordionItem](../rhodist-pilot-webawesome/awesome-me-webawesome-waaccordionitem.md) | @awesome.me/webawesome | Lit | 77.2 | Both can open and close, control another part, respond to keys and be disabled. | Only this one can open a popup. Only WaAccordionItem can appear only sometimes, and has a button in a heading and room for content in a region. Not found in this one: what it is for. |
| [ListboxButton](headlessui-vue-listboxbutton.md) | @headlessui/vue | Vue | 83.5 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus. Not found in either: what it is for. |
| [DatePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus and carry a label. Only DatePickerTrigger can appear only sometimes, has a button that can react to hover, and has room for content in a button. Not found in either: what it is for. |
| [DateRangePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus and carry a label. Only DateRangePickerTrigger can appear only sometimes, has a button that can react to hover, and has room for content in a button. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
