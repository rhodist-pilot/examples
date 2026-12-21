---
name: FileUpload.RejectedFile
repository: rhodist-pilot/spark-web
source: packages/components/src/file-upload/FileUploadRejectedFile.tsx
framework: React
written or installed: written
owner: none
score: 80.01
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FileUpload.RejectedFile

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FileUpload.RejectedFile
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FileUpload.RejectedFile"]{1.0000, 1.0000, 0.8333, 0.7125, 0.7800, 0.1667, 0.9167, 0.8819, 0.8000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 61462 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8084 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["FileUpload.RejectedFile"]
  p1["RejectedFileDeleteTrigger"] --> c
  p2["WarningOutline"] --> c
```

## Similarity

```mermaid
quadrantChart
    title FileUpload.RejectedFile
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FileUpload.RejectedFile: [0.93, 0.50] radius: 8, color: #1a7f37
    Pagination.FirstPageTrigger: [0.71, 0.55]
    Pagination.LastPageTrigger: [0.71, 0.55]
    Pagination.NextTrigger: [0.71, 0.55]
    Pagination.PrevTrigger: [0.71, 0.55]
    Pagination.Item: [0.70, 0.57]
    Button: [0.62, 0.59]
    A11yButton: [0.62, 0.16]
    Tabs.List: [0.62, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Pagination.FirstPageTrigger has a link that can go somewhere, and has a link in a list item and an icon in a link. |
| [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Pagination.LastPageTrigger has a link that can go somewhere, and has a link in a list item and an icon in a link. |
| [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Pagination.NextTrigger has a link that can go somewhere, and has a link in a list item and an icon in a link. |
| [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Pagination.PrevTrigger has a link that can go somewhere, and has a link in a list item and an icon in a link. |
| [Pagination.Item](spark-ui-components-pagination-item.md) | @spark-ui/components | React | 84.2 | Both are list items. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon that can draw a picture, and has an icon in a list item and text in a list item. Only Pagination.Item has a link that can go somewhere, and has a link in a button and room for content in a link. |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | This one is a list item and Button is a button. Only this one has an icon in a list item, a button in a list item and text in a list item. |
| [A11yButton](spark-a11ybutton.md) | spark | React | 59.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | This one is a list item and A11yButton is a region. Only this one has an icon in a list item, a button in a list item and text in a list item. Only A11yButton has an icon in a button, a button in a region and text in a button. |
| [Tabs.List](spark-ui-components-tabs-list.md) | @spark-ui/components | React | 85.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a list item, a button in a list item and a list item. Only Tabs.List has an icon in a button, text in a button and a button. Not found in Tabs.List: what it is for. |
