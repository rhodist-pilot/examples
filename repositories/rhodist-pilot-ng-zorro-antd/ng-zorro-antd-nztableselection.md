---
name: NzTableSelection
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/addon/selection.component.ts
framework: Angular
written or installed: written
owner: none
score: 68.26
findings:
  - changelog
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - pluralization
  - state coverage
  - test existence
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzTableSelection

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTableSelection
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTableSelection"]{1.0000, 1.0000, 0.7500, 0.0000, 0.0000, 0.5952, 0.9167, 1.0000, 0.8000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: listOfSelections, checked, disabled, indeterminate, label, showCheckbox, showRowSelection, onCheckedChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 143.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 21.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: checked, disabled, indeterminate, showCheckbox, showRowSelection. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-dropdown-menu"] --> c["NzTableSelection"]
  c --> u0["NzThSelection"]
```

**Components built on NzTableSelection**

- [NzThSelection](ng-zorro-antd-nzthselection.md)

## Similarity

```mermaid
quadrantChart
    title NzTableSelection
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTableSelection: [0.93, 0.50] radius: 8, color: #1a7f37
    NzThSelection: [0.59, 0.38]
    NzTableFilter: [0.45, 0.51]
    NzThAddOn: [0.36, 0.38]
    NzTdAddOn: [0.36, 0.50]
    NzCheckList: [0.34, 0.53]
    NzCheckListContent: [0.34, 0.55]
    NzTabNavOperation: [0.27, 0.61]
    NzCarousel: [0.25, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzThSelection](ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both have text that can change a value and hold a value, and have a list item that can be pressed and show content. | Only this one has text. Only NzThSelection has room for content in a column header and text in a column header. Not found in this one: what it is for. |
| [NzTableFilter](ng-zorro-antd-nztablefilter.md) | ng-zorro-antd | Angular | 69.2 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has text that can carry a label. Only NzTableFilter has a button that can be disabled and be pressed, and has text in a list item. Not found in either: what it is for. |
| [NzThAddOn](ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both can react to hover, have text that can change a value and hold a value, and have a list item that can be pressed. | Only this one has text that can carry a label. Only NzThAddOn has a column header that can be pressed, and has a button that can be disabled and be pressed. Not found in this one: what it is for. |
| [NzTdAddOn](ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both can appear only sometimes, and have text that can change a value, hold a value and carry a label. | Only this one can react to hover, and has a list item that can be pressed and show content. Only NzTdAddOn has a button in a cell, room for content in a cell and text in a cell. Not found in this one: what it is for. |
| [NzCheckList](ng-zorro-antd-nzchecklist.md) | ng-zorro-antd | Angular | 70.2 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one can react to hover, has text that can carry a label, and has a list item in a list. Only NzCheckList has a button that can be pressed, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.0 | Both can be pressed and appear only sometimes, and have text that can change a value and hold a value. | Only this one can react to hover, has text that can carry a label, and has a list item in a list. Only NzCheckListContent has a button that can be pressed, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both can react to hover, have a list item that can be pressed and show content, and have a list item in a list. | Only this one has text that can change a value, hold a value and carry a label. Only NzTabNavOperation has a button that can be hidden, take focus and be pressed. Not found in this one: what it is for. |
| [NzCarousel](ng-zorro-antd-nzcarousel.md) | ng-zorro-antd | Angular | 73.2 | Both can carry a label, have a list item that can be pressed and show content, and have a list item in a list. | Only this one has text that can change a value, hold a value and carry a label. Only NzCarousel can take focus, and has a button that can carry a label and be pressed. Not found in either: what it is for. |
