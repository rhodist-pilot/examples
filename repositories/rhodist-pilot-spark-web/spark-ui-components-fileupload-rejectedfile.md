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
rhodist version: source-253f0ffe9790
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

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 61.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 8.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
