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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzShowIcon, nzHideUnMatched, nzBlockNode, nzExpandAll, nzSelectMode, nzCheckStrictly, nzShowExpand, nzShowLine, nzCheckable, nzAsyncData, nzDraggable, nzMultiple, nzExpandedIcon, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzVirtualHeight, nzTreeTemplate, nzBeforeDrop, nzData, nzExpandedKeys, nzSelectedKeys, nzCheckedKeys, nzSearchValue, nzSearchFunc, onNzExpandedKeysChange, onNzSelectedKeysChange, onNzCheckedKeysChange, onNzSearchValueChange, onNzClick, onNzDblClick, onNzContextMenu, onNzCheckboxChange, onNzExpandChange, onNzOnDragStart, onNzOnDragEnter, onNzOnDragOver, onNzOnDragLeave, onNzOnDrop, onNzOnDragEnd. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 142802 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20092 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 62.2 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzExpandAll, nzSelectMode, nzCheckStrictly, nzShowLine, nzCheckable, nzAsyncData, nzMultiple, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 450 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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
