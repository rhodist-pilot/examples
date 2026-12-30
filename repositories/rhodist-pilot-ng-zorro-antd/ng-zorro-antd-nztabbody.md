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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: content, active, animated. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 17.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzTabBody
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTabBody: [0.93, 0.50] radius: 8, color: #1a7f37
    CarouselItem: [0.27, 0.46]
    FocusGuard: [0.27, 0.45]
    FilterDropdownClear: [0.23, 0.52]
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
| [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) | @base-ui/react | React | 76.0 | Both can be hidden, take focus and show content. | Not found in this one: what it is for. |
| [FilterDropdownClear](../mui-base-ui/base-ui-react-filterdropdownclear.md) | @base-ui/react | React | 79.8 | Both can be hidden, take focus and show content. | Only FilterDropdownClear has a button that can be pressed. Not found in this one: what it is for. Not found in FilterDropdownClear: what it is for and what it is made of. |
| [MenuClear](../mui-base-ui/base-ui-react-menuclear.md) | @base-ui/react | React | 87.1 | Both can be hidden, take focus and show content. | Only MenuClear has a button that can be pressed. Not found in this one: what it is for. Not found in MenuClear: what it is for and what it is made of. |
| [TabPanel](../rhodist-pilot-headlessui/headlessui-vue-tabpanel.md) | @headlessui/vue | Vue | 83.6 | Both can be hidden, take focus and show content. | Only TabPanel can appear only sometimes, and has a tab panel that can carry a label. Not found in this one: what it is for. Not found in TabPanel: what it is for and what it is made of. |
| [AccordionContent](../rhodist-pilot-primitives/radix-ui-react-accordion-accordioncontent.md) | @radix-ui/react-accordion | React | 75.1 | Both can be hidden and show content. | Only this one can take focus. Not found in this one: what it is for. Not found in AccordionContent: what it is made of. |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Only this one can take focus. Not found in this one: what it is for. Not found in AlertDialog.Overlay: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden and show content. | Only this one can take focus. Not found in this one: what it is for. Not found in Avatar.Placeholder: what it is for and what it is made of. |
