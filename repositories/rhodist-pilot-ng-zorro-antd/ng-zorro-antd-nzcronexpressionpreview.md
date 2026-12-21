---
name: NzCronExpressionPreview
repository: rhodist-pilot/ng-zorro-antd
source: components/cron-expression/cron-expression-preview.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 67.25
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
rhodist version: source-42e1f44fabbe
---

# NzCronExpressionPreview

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCronExpressionPreview
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzCronExpressionPreview"]{0.5555, 1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.6667, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: TimeList, visible, locale, nzSemantic, onLoadMorePreview. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 33577 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzCronExpressionPreview"] --> u0["NzCronExpression"]
```

**Components built on NzCronExpressionPreview**

- [NzCronExpression](ng-zorro-antd-nzcronexpression.md)

## Similarity

```mermaid
quadrantChart
    title NzCronExpressionPreview
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCronExpressionPreview: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemActions: [0.45, 0.53]
    List.Item: [0.44, 0.60]
    FixedWidgets: [0.40, 0.59]
    NavigationMenuItem · bits-ui: [0.36, 0.52]
    Breadcrumb.Item: [0.30, 0.64]
    Li · docs: [0.30, 0.30]
    Li · naive-ui: [0.30, 0.59]
    NavigationMenuItem · base-ui/react: [0.30, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one can be pressed. Not found in this one: what it is for. |
| [List.Item](../rhodist-pilot-ant-design/antd-list-item.md) | antd | React | 73.0 | Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one can be pressed. Only List.Item has room for content. Not found in either: what it is for. |
| [FixedWidgets](ng-zorro-antd-fixedwidgets.md) | ng-zorro-antd | Angular | 72.7 | Both can be pressed, have a list item that can show content, and have a list item in a list and a list. | Only this one can appear only sometimes. Only FixedWidgets has an icon that can draw a picture, and has an icon in an image and an image. Not found in either: what it is for. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes, and have a list item that can show content. | Only this one can be pressed, and has a list item in a list and a list. Only NavigationMenuItem · bits-ui has a list item and room for content. Not found in this one: what it is for. |
| [Breadcrumb.Item](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 75.4 | Both have a list item that can show content. | Only this one can be pressed and appear only sometimes, and has a list item in a list. Only Breadcrumb.Item has a list item. Not found in this one: what it is for. |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both have a list item that can show content. | Only this one can be pressed and appear only sometimes, and has a list item in a list. Only Li · docs has a list item. Not found in this one: what it is for. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both have a list item that can show content. | Only this one can be pressed and appear only sometimes, and has a list item in a list. Only Li · naive-ui has a list item. Not found in this one: what it is for. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 80.3 | Both have a list item that can show content. | Only this one can be pressed and appear only sometimes, and has a list item in a list. Only NavigationMenuItem · @base-ui/react has a list item. Not found in this one: what it is for. |
