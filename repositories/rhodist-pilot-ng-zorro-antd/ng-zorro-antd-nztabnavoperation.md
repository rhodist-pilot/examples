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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: items, addable, addIcon, onAddClicked, onSelected. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 129433 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19436 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
