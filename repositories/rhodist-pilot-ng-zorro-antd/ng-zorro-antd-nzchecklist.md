---
name: NzCheckList
repository: rhodist-pilot/ng-zorro-antd
source: components/check-list/check-list.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 70.21
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - pluralization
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

# NzCheckList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCheckList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCheckList"]{1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.8571, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzItems, nzVisible, nzIndex, nzProgress, nzTriggerRender, nzTitle, nzFooter, onNzHide. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 217.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 33.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-check-list-button"] --> c["NzCheckList"]
  p1["nz-check-list-content"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzCheckList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCheckList: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCheckListContent: [0.56, 0.52]
    NzTableFilter: [0.42, 0.48]
    NzThAddOn: [0.39, 0.35]
    NzTableSelection: [0.34, 0.47]
    Home: [0.32, 0.17]
    NzThSelection: [0.32, 0.34]
    NzTdAddOn: [0.31, 0.46]
    Toast: [0.22, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.2 | Both have text that can change a value and hold a value, have a heading that can show content, and have a button that can show content. | Not found in either: what it is for. |
| [NzTableFilter](ng-zorro-antd-nztablefilter.md) | ng-zorro-antd | Angular | 69.2 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one has an icon that can draw a picture. Only NzTableFilter can react to hover, has a button that can be disabled, and has text in a list item. Not found in either: what it is for. |
| [NzThAddOn](ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one has a heading, a button and text. Only NzThAddOn can react to hover, has a button that can be disabled, and has room for content in a column header. Not found in this one: what it is for. |
| [NzTableSelection](ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one has a button that can be pressed, and has an icon that can draw a picture. Only NzTableSelection can react to hover, has text that can carry a label, and has a list item in a list. Not found in either: what it is for. |
| [Home](../rhodist-pilot-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) | playground-react | React | 50.6 | Both can hold a value and change a value, and have a button that can show content and be pressed. | Only this one has a heading that can show content. Only Home can be read-only, appear elsewhere on the page and be hidden. Not found in either: what it is for. |
| [NzThSelection](ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one has a button that can be pressed, and has a heading. Only NzThSelection can react to hover, has text that can carry a label, and has room for content in a column header. Not found in this one: what it is for. |
| [NzTdAddOn](ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both can appear only sometimes, and have text that can change a value, hold a value and show content. | Only this one has a heading that can show content, and has a button that can show content and be pressed. Only NzTdAddOn has text that can carry a label, and has a button in a cell and room for content in a cell. Not found in this one: what it is for. |
| [Toast](../rhodist-pilot-spark-web/spark-ui-components-toast.md) | @spark-ui/components | React | 74.8 | Both have a heading that can show content, have a button that can show content and be pressed, and have text that can show content. | Only this one has text that can change a value and hold a value. Only Toast can carry a description, and has a button that can be hidden and react to focus. Not found in either: what it is for. |
