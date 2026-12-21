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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 77. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1244 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 65237 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9459 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 30.4 KB of code from outside its repository, most of it from @tanstack/virtual-core, @tanstack/vue-virtual. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
    DropdownMenuTrigger: [0.31, 0.46]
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
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 78.9 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus and carry a label. Only DropdownMenuTrigger can appear only sometimes. Not found in this one: what it is for. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus and carry a label. Only MenuTrigger can appear only sometimes, and has room for content in a button. Not found in either: what it is for. |
| [WaAccordionItem](../rhodist-pilot-webawesome/awesome-me-webawesome-waaccordionitem.md) | @awesome.me/webawesome | Lit | 77.2 | Both can open and close, control another part, respond to keys and be disabled. | Only this one can open a popup. Only WaAccordionItem can appear only sometimes, and has a button in a heading and room for content in a region. Not found in this one: what it is for. |
| [ListboxButton](headlessui-vue-listboxbutton.md) | @headlessui/vue | Vue | 83.5 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus. Not found in either: what it is for. |
| [DatePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus and carry a label. Only DatePickerTrigger can appear only sometimes, has a button that can react to hover, and has room for content in a button. Not found in either: what it is for. |
| [DateRangePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can take focus and carry a label. Only DateRangePickerTrigger can appear only sometimes, has a button that can react to hover, and has room for content in a button. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
