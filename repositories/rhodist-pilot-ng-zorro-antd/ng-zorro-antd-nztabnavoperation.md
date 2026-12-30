---
name: NzTabNavOperation
repository: rhodist-pilot/ng-zorro-antd
source: components/tabs/tab-nav-operation.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 74.8
findings:
  - accessibility tests
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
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

# NzTabNavOperation

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTabNavOperation
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTabNavOperation"]{0.7895, 1.0000, 1.0000, 0.0000, 0.6000, 0.5952, 0.9167, 1.0000, 0.8000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: items, addable, addIcon, onAddClicked, onSelected. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 129.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-dropdown-menu"] --> c["NzTabNavOperation"]
  c --> u0["NzTabNavBar"]
```

**Components built on NzTabNavOperation**

- [NzTabNavBar](ng-zorro-antd-nztabnavbar.md)

## Similarity

```mermaid
quadrantChart
    title NzTabNavOperation
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTabNavOperation: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTabNavBar: [0.45, 0.52]
    NzCarousel: [0.33, 0.47]
    FilterDropdownClear: [0.33, 0.58]
    MenuClear: [0.33, 0.70]
    InnerPopup: [0.32, 0.38]
    NzPaginationSimple: [0.31, 0.45]
    NzPaginationDefault: [0.31, 0.37]
    NzListItemActions: [0.31, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTabNavBar](ng-zorro-antd-nztabnavbar.md) | ng-zorro-antd | Angular | 75.8 | Both have a button that can be hidden and react to hover, and have a list item that can be pressed and show content. | Only NzTabNavBar can respond to keys, and has a tab that can take focus and be pressed. Not found in NzTabNavBar: what it is for. |
| [NzCarousel](ng-zorro-antd-nzcarousel.md) | ng-zorro-antd | Angular | 73.2 | Both can take focus, have a list item that can be pressed and show content, and have a button that can be pressed. | Only this one has a button that can be hidden and react to hover. Only NzCarousel has a button that can carry a label, and has a button in a list item. Not found in NzCarousel: what it is for. |
| [FilterDropdownClear](../mui-base-ui/base-ui-react-filterdropdownclear.md) | @base-ui/react | React | 79.8 | Both can show content, and have a button that can be hidden, take focus and be pressed. | Only this one has a button that can react to hover, and has a list item that can be pressed and show content. Not found in FilterDropdownClear: what it is for and what it is made of. |
| [MenuClear](../mui-base-ui/base-ui-react-menuclear.md) | @base-ui/react | React | 87.1 | Both can show content, and have a button that can be hidden, take focus and be pressed. | Only this one has a button that can react to hover, and has a list item that can be pressed and show content. Not found in MenuClear: what it is for and what it is made of. |
| [InnerPopup](ng-zorro-antd-innerpopup.md) | ng-zorro-antd | Angular | 67.3 | Both can react to hover, have a list item that can be pressed, have a button that can be pressed, and have a list item in a list. | Only this one has a button that can be hidden and take focus. Only InnerPopup has a button in a list item. Not found in InnerPopup: what it is for. |
| [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) | ng-zorro-antd | Angular | 71.6 | Both are lists. Both can appear only sometimes, have a list item that can be pressed and show content, and have a list item in a list. | Only this one has a button that can be hidden, react to hover and take focus. Only NzPaginationSimple has a list item that can be disabled and carry a label, and has a text field that can respond to keys. |
| [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both are lists. Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one has a button that can be hidden and react to hover, and has a list item that can be pressed. Only NzPaginationDefault has a list item that can be disabled. |
| [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both are lists. Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one has a button that can be hidden and react to hover, and has a list item that can be pressed. Only NzListItemActions has text in a list item. |
