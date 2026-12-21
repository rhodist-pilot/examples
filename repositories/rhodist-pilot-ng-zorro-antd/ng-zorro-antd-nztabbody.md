---
name: NzTabBody
repository: rhodist-pilot/ng-zorro-antd
source: components/tabs/tab-body.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 78.84
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzTabBody

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTabBody
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTabBody"]{1.0000, 1.0000, 1.0000, 0.0000, 0.4800, 0.5952, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content, active, animated. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 17649 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzTabBody
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTabBody: [0.93, 0.50] radius: 8, color: #1a7f37
    CarouselItem: [0.27, 0.46]
    FocusGuard: [0.27, 0.44]
    FilterDropdownClear: [0.23, 0.49]
    MenuClear: [0.23, 0.64]
    TabPanel: [0.18, 0.58]
    AccordionContent: [0.17, 0.44]
    AlertDialog.Overlay: [0.17, 0.43]
    Avatar.Placeholder: [0.17, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CarouselItem](../rhodist-pilot-naive-ui/naive-ui-carouselitem.md) | naive-ui | Vue | 76.4 | Both can be hidden, take focus and show content. | Only CarouselItem has room for content in an option. Not found in this one: what it is for. |
| [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) | @base-ui/react | React | 75.0 | Both can be hidden, take focus and show content. | Not found in this one: what it is for. |
| [FilterDropdownClear](../mui-base-ui/base-ui-react-filterdropdownclear.md) | @base-ui/react | React | 78.2 | Both can be hidden, take focus and show content. | Only FilterDropdownClear has a button that can be pressed. Not found in this one: what it is for. Not found in FilterDropdownClear: what it is for and what it is made of. |
| [MenuClear](../mui-base-ui/base-ui-react-menuclear.md) | @base-ui/react | React | 87.1 | Both can be hidden, take focus and show content. | Only MenuClear has a button that can be pressed. Not found in this one: what it is for. Not found in MenuClear: what it is for and what it is made of. |
| [TabPanel](../rhodist-pilot-headlessui/headlessui-vue-tabpanel.md) | @headlessui/vue | Vue | 83.6 | Both can be hidden, take focus and show content. | Only TabPanel can appear only sometimes, and has a tab panel that can carry a label. Not found in this one: what it is for. Not found in TabPanel: what it is for and what it is made of. |
| [AccordionContent](../rhodist-pilot-primitives/radix-ui-react-accordion-accordioncontent.md) | @radix-ui/react-accordion | React | 75.1 | Both can be hidden and show content. | Only this one can take focus. Not found in this one: what it is for. Not found in AccordionContent: what it is made of. |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Only this one can take focus. Not found in this one: what it is for. Not found in AlertDialog.Overlay: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden and show content. | Only this one can take focus. Not found in this one: what it is for. Not found in Avatar.Placeholder: what it is for and what it is made of. |
