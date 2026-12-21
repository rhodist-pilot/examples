---
name: Menu
repository: rhodist-pilot/naive-ui
source: src/menu/src/Menu.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 47.34
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Menu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Menu"]{0.0000, 1.0000, 0.6108, 0.2143, 0.0000, 0.5000, 0.6489, 1.0000, 0.7000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: options, collapsed, collapsedWidth, iconSize, collapsedIconSize, rootIndent, indent, labelField, keyField, childrenField, disabledField, defaultExpandAll, defaultExpandedKeys, expandedKeys, value, defaultValue, mode, watchProps, disabled, show, inverted, onUpdate:expandedKeys, onUpdateExpandedKeys, onUpdateValue, onUpdate:value, expandIcon, renderIcon, renderLabel, renderExtra, dropdownProps, accordion, nodeProps, dropdownPlacement, responsive, items, onOpenNamesChange, onSelect, onExpandedNamesChange, expandedNames, defaultExpandedNames. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 201169 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 27308 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 281.5 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: options, collapsed, defaultExpandedKeys, expandedKeys, value, defaultValue, mode, watchProps, onUpdate:expandedKeys, onUpdateExpandedKeys, onUpdateValue, onUpdate:value, expandIcon, renderIcon, renderLabel, renderExtra, dropdownProps, nodeProps, dropdownPlacement, items, onOpenNamesChange, onSelect, onExpandedNamesChange, expandedNames, defaultExpandedNames. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 40. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 664 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 12 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["VOverflow"] --> c["Menu"]
  p1["VResizeObserver"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Menu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu: [0.93, 0.50] radius: 8, color: #1a7f37
    Callout: [0.40, 0.70]
    NzSpace: [0.40, 0.85]
    NzTreeNode: [0.40, 0.79]
    Src: [0.40, 0.97]
    WaPopup: [0.40, 0.90]
    NzCodeEditor: [0.36, 0.77]
    NzSpin: [0.36, 0.91]
    AccordionDemoTransitions: [0.36, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Callout](../rhodist-pilot-bits-ui/docs-callout.md) | docs | Svelte | 59.6 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzSpace](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzspace.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzTreeNode](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztreenode.md) | ng-zorro-antd | Angular | 64.5 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [Src](../vueuc/vueuc-es-overflow-src-index-src.md) | vueuc | Vue | 77.9 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [WaPopup](../rhodist-pilot-webawesome/awesome-me-webawesome-wapopup.md) | @awesome.me/webawesome | Lit | 71.4 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzCodeEditor](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcodeeditor.md) | ng-zorro-antd | Angular | 63.8 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzSpin](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzspin.md) | ng-zorro-antd | Angular | 72.0 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content, and have text. | Only this one has room for content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
