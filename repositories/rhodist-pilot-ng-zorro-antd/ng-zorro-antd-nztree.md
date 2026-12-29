---
name: NzTree
repository: rhodist-pilot/ng-zorro-antd
source: components/tree/tree.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 63.87
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - form field name
  - import hygiene
  - input defaults
  - input documentation
  - labels from page
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzTree

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTree
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTree"]{0.5625, 1.0000, 0.7629, 0.0000, 0.5692, 0.5952, 0.7750, 1.0000, 0.0000, 0.3600, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzShowIcon, nzHideUnMatched, nzBlockNode, nzExpandAll, nzSelectMode, nzCheckStrictly, nzShowExpand, nzShowLine, nzCheckable, nzAsyncData, nzDraggable, nzMultiple, nzExpandedIcon, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzVirtualHeight, nzTreeTemplate, nzBeforeDrop, nzData, nzExpandedKeys, nzSelectedKeys, nzCheckedKeys, nzSearchValue, nzSearchFunc, onNzExpandedKeysChange, onNzSelectedKeysChange, onNzCheckedKeysChange, onNzSearchValueChange, onNzClick, onNzDblClick, onNzContextMenu, onNzCheckboxChange, onNzExpandChange, onNzOnDragStart, onNzOnDragEnter, onNzOnDragOver, onNzOnDragLeave, onNzOnDrop, onNzOnDragEnd. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 142.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 62.2 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzExpandAll, nzSelectMode, nzCheckStrictly, nzShowLine, nzCheckable, nzAsyncData, nzMultiple, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 450 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["nz-tree-node"] --> c["NzTree"]
  c --> u0["NzTreeSelect"]
```

**Components built on NzTree**

- [NzTreeSelect](ng-zorro-antd-nztreeselect.md)

## Similarity

```mermaid
quadrantChart
    title NzTree
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTree: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeNodeBuiltin: [0.38, 0.46]
    CodeMirror · codesandbox/sandpack-react: [0.33, 0.52]
    CodeMirror · codesandbox/sandpack-react: [0.33, 0.52]
    Home: [0.32, 0.22]
    Base: [0.31, 0.56]
    Typography.Paragraph: [0.31, 0.69]
    Typography.Text: [0.31, 0.69]
    Typography.Title: [0.31, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTreeNodeBuiltin](ng-zorro-antd-nztreenodebuiltin.md) | ng-zorro-antd | Angular | 61.5 | Both can take drag and drop, be hidden and carry a label, and have text that can show content. | Not found in NzTreeNodeBuiltin: what it is for. |
| [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-codemirror.md) | @codesandbox/sandpack-react | React | 64.9 | Both are text fields. Both can carry a label and appear only sometimes, have text that can show content, and have a text field. | Only this one can take drag and drop, be hidden and be pressed. Only CodeMirror · @codesandbox/sandpack-react has a text field that can suggest entries, respond to keys and take focus. |
| [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-codemirror.md) | @codesandbox/sandpack-react | React | 64.9 | Both are text fields. Both can carry a label and appear only sometimes, have text that can show content, and have a text field. | Only this one can take drag and drop, be hidden and be pressed. Only CodeMirror · @codesandbox/sandpack-react has a text field that can suggest entries, respond to keys and take focus. |
| [Home](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) | playground-react | React | 47.2 | Both are text fields. Both can be hidden and appear only sometimes, have text that can show content, and have a text field. | Only this one can take drag and drop, carry a label and be pressed. Only Home can be read-only and appear elsewhere on the page, and has a text field that can show a hint. |
| [Base](../rhodist-pilot-ant-design/antd-base.md) | antd | React | 67.3 | Both are text fields. Both can be hidden, carry a label and be pressed, and have text that can show content. | Only this one can take drag and drop. Only Base has text that can react to hover, has a text field that can be disabled, and has a button that can take focus. |
| [Typography.Paragraph](../rhodist-pilot-ant-design/antd-typography-paragraph.md) | antd | React | 75.5 | Both are text fields. Both can be hidden, carry a label and be pressed, and have text that can show content. | Only this one can take drag and drop. Only Typography.Paragraph has text that can react to hover, has a text field that can be disabled, and has a button that can take focus. |
| [Typography.Text](../rhodist-pilot-ant-design/antd-typography-text.md) | antd | React | 75.5 | Both are text fields. Both can be hidden, carry a label and be pressed, and have text that can show content. | Only this one can take drag and drop. Only Typography.Text has text that can react to hover, has a text field that can be disabled, and has a button that can take focus. |
| [Typography.Title](../rhodist-pilot-ant-design/antd-typography-title.md) | antd | React | 75.8 | Both are text fields. Both can be hidden, carry a label and be pressed, and have text that can show content. | Only this one can take drag and drop. Only Typography.Title has text that can react to hover, has a text field that can be disabled, and has a button that can take focus. |
