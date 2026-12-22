---
name: ComboboxOptions
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/combobox/combobox.ts
framework: Vue
written or installed: written
owner: none
score: 79.34
findings:
  - component description
  - edge case coverage
  - few todos
  - focus management
  - form integration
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
rhodist version: source-28849daf2d67
---

# ComboboxOptions

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxOptions
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComboboxOptions"]{0.8889, 1.0000, 1.0000, 0.0714, 0.8308, 1.0000, 0.5333, 1.0000, 1.0000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, static, unmount, hold. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 77. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1244 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 65237 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 30.4 KB of code from outside its repository, most of it from @tanstack/virtual-core, @tanstack/vue-virtual. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["VirtualProvider"] --> c["ComboboxOptions"]
  c --> u0["ComboboxCountries"]
  c --> u1["ComboboxOpenOnFocus"]
  c --> u2["ComboboxVirtualWithEmptyStates"]
  c --> u3["ComboboxWithPureTailwind"]
  c --> u4["CommandPalette"]
  c --> u5["CommandPaletteWithGroups"]
  c --> u6["Form"]
  c --> u7["MultiSelect"]
  c --> u8["VirtualExample"]
```

**Components built on ComboboxOptions**

- [ComboboxCountries](playground-vue-comboboxcountries.md)
- [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md)
- [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md)
- [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md)
- [CommandPalette](playground-vue-commandpalette.md)
- [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md)
- [Form](playground-vue-form.md)
- [MultiSelect](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md)
- [VirtualExample](playground-vue-virtualexample.md)

## Similarity

```mermaid
quadrantChart
    title ComboboxOptions
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxOptions: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandList: [0.54, 0.22]
    ListboxOptions: [0.44, 0.55]
    SelectList: [0.42, 0.55]
    RefOptionList · rc-component/tree-select: [0.38, 0.39]
    RefOptionList · rc-component/select: [0.37, 0.29]
    SelectContent: [0.31, 0.42]
    Carousel: [0.20, 0.16]
    WaSelect: [0.17, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommandList](../rhodist-pilot-bits-ui/bits-ui-commandlist.md) | bits-ui | Svelte | 62.7 | Both are list boxes. Both have a list box that can carry a label and show content, and have room for content in a list box. | Only this one has a list box that can be pressed and take several choices. Only CommandList has room for content. |
| [ListboxOptions](headlessui-vue-listboxoptions.md) | @headlessui/vue | Vue | 82.1 | Both are list boxes. Both have a list box that can take several choices, carry a label and show content. | Only this one can appear only sometimes, has a list box that can be pressed, and has room for content in a list box. Only ListboxOptions has a list box that can track an active item, run in a set direction and respond to keys. |
| [SelectList](../mui-base-ui/base-ui-react-selectlist.md) | @base-ui/react | React | 82.2 | Both are list boxes. Both have a list box that can take several choices and show content. | Only this one has a list box that can be pressed and carry a label, and has room for content in a list box. Only SelectList has a list box that can be read-only and scroll. |
| [RefOptionList · @rc-component/tree-select](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) | @rc-component/tree-select | React | 72.7 | Both are list boxes. Both can appear only sometimes, and have a list box that can be pressed and show content. | Only this one has a list box that can take several choices and carry a label, and has room for content in a list box. Only RefOptionList · @rc-component/tree-select can be hidden, and has text that can announce changes and show content. |
| [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 66.7 | Both are list boxes. Both can carry a label, and have a list box that can be pressed and show content. | Only this one has a list box that can take several choices. Only RefOptionList · @rc-component/select can be selected and scroll, and has a group that can carry a label. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one has a list box that can be pressed, take several choices and carry a label. Only SelectContent can appear elsewhere on the page, respond to keys and take focus. |
| [Carousel](../rhodist-pilot-naive-ui/naive-ui-carousel.md) | naive-ui | Vue | 59.2 | Both are list boxes. Both can be pressed, appear only sometimes and show content, and have a list box. | Only this one has a list box that can be pressed, take several choices and carry a label. Only Carousel has a button that can be selected, react to hover and respond to keys. |
| [WaSelect](../rhodist-pilot-webawesome/awesome-me-webawesome-waselect.md) | @awesome.me/webawesome | Lit | 72.4 | Both have a list box that can be pressed, take several choices, carry a label and show content. | Only WaSelect has a combo box that can carry a description and show a hint, and has a list box that can open and close. Not found in WaSelect: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
