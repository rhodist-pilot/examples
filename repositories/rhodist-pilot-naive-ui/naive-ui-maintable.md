---
name: MainTable
repository: rhodist-pilot/naive-ui
source: src/data-table/src/MainTable.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 71.47
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# MainTable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MainTable
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["MainTable"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 335944 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 46478 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 315.8 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["TableBody"] --> c["MainTable"]
  p1["TableHeader"] --> c
  c --> u0["DataTable"]
```

**Components built on MainTable**

- [DataTable](naive-ui-datatable.md)

## Similarity

```mermaid
quadrantChart
    title MainTable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MainTable: [0.93, 0.50] radius: 8, color: #1a7f37
    Body: [0.55, 0.31]
    Card: [0.46, 0.43]
    NotificationProvider: [0.45, 0.43]
    LayoutSider: [0.43, 0.49]
    Message: [0.43, 0.29]
    NotificationEnvironment: [0.42, 0.30]
    Notification: [0.41, 0.34]
    Tag: [0.40, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Body](naive-ui-body.md) | naive-ui | Vue | 60.4 | Both can scroll, have a table that can react to hover, have a row group that can show content, and have text that can be disabled. | Not found in either: what it is for. |
| [Card](naive-ui-card.md) | naive-ui | Vue | 67.3 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Not found in either: what it is for. |
| [NotificationProvider](naive-ui-notificationprovider.md) | naive-ui | Vue | 67.0 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only NotificationProvider can appear elsewhere on the page. Not found in either: what it is for. |
| [LayoutSider](naive-ui-layoutsider.md) | naive-ui | Vue | 70.6 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has a row group and room for content. Only LayoutSider has an icon that can draw a picture. Not found in this one: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has a row group in a table and a row in a row group. Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has a row group that can show content. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, has a row group that can show content, and has a row group in a table. Not found in either: what it is for. |
| [Tag](naive-ui-tag.md) | naive-ui | Vue | 67.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, has a row group that can show content, and has a row group in a table. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
