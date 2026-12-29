---
name: NzCheckListContent
repository: rhodist-pilot/ng-zorro-antd
source: components/check-list/check-list-content.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 70.99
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
  - keyboard operability
  - pluralization
  - semantic elements
  - state coverage
  - translatable text
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzCheckListContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCheckListContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzCheckListContent"]{0.7692, 1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.8000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: locale, items, index, progress, title, footer, onClosePopover, onHide. Say what each one controls, which values it accepts and its default. _Effort: small._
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
- **Bundle size.** The component's code is 104.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 17.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-progress"] --> c["NzCheckListContent"]
  c --> u0["NzCheckList"]
```

**Components built on NzCheckListContent**

- [NzCheckList](ng-zorro-antd-nzchecklist.md)

## Similarity

```mermaid
quadrantChart
    title NzCheckListContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCheckListContent: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCheckList: [0.56, 0.49]
    NzTableFilter: [0.42, 0.47]
    NzThAddOn: [0.39, 0.33]
    NzTableSelection: [0.34, 0.45]
    Home: [0.32, 0.16]
    NzThSelection: [0.32, 0.33]
    NzTdAddOn: [0.31, 0.45]
    Toast: [0.22, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzCheckList](ng-zorro-antd-nzchecklist.md) | ng-zorro-antd | Angular | 70.2 | Both have text that can change a value and hold a value, have a heading that can show content, and have a button that can show content. | Not found in either: what it is for. |
| [NzTableFilter](ng-zorro-antd-nztablefilter.md) | ng-zorro-antd | Angular | 69.2 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one has an icon that can draw a picture. Only NzTableFilter can react to hover, has a button that can be disabled, and has text in a list item. Not found in either: what it is for. |
| [NzThAddOn](ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both have text that can change a value and hold a value, and have a button that can show content and be pressed. | Only this one has a heading, a button and text. Only NzThAddOn can react to hover, has a button that can be disabled, and has room for content in a column header. Not found in this one: what it is for. |
| [NzTableSelection](ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one has a button that can be pressed, and has an icon that can draw a picture. Only NzTableSelection can react to hover, has text that can carry a label, and has a list item in a list. Not found in either: what it is for. |
| [Home](../rhodist-pilot-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) | playground-react | React | 50.6 | Both can hold a value and change a value, and have a button that can show content and be pressed. | Only this one has a heading that can show content. Only Home can be read-only, appear elsewhere on the page and be hidden. Not found in either: what it is for. |
| [NzThSelection](ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one has a button that can be pressed, and has a heading. Only NzThSelection can react to hover, has text that can carry a label, and has room for content in a column header. Not found in this one: what it is for. |
| [NzTdAddOn](ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both can appear only sometimes, and have text that can change a value, hold a value and show content. | Only this one has a heading that can show content, and has a button that can show content and be pressed. Only NzTdAddOn has text that can carry a label, and has a button in a cell and room for content in a cell. Not found in this one: what it is for. |
| [Toast](../rhodist-pilot-spark-web/spark-ui-components-toast.md) | @spark-ui/components | React | 74.8 | Both have a heading that can show content, have a button that can show content and be pressed, and have text that can show content. | Only this one has text that can change a value and hold a value. Only Toast can carry a description, and has a button that can be hidden and react to focus. Not found in either: what it is for. |
