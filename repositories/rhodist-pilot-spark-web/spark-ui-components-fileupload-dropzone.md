---
name: FileUpload.Dropzone
repository: rhodist-pilot/spark-web
source: packages/components/src/file-upload/FileUploadDropzone.tsx
framework: React
written or installed: written
owner: none
score: 79.42
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# FileUpload.Dropzone

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FileUpload.Dropzone
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FileUpload.Dropzone"]{0.8636, 1.0000, 0.7500, 0.5625, 0.8308, 0.1667, 0.8375, 0.8819, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 32.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className, unstyled. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 23 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DropzoneContext"] --> c["FileUpload.Dropzone"]
  c --> u0["A11yFileUpload"]
```

**Components built on FileUpload.Dropzone**

- [A11yFileUpload](spark-a11yfileupload.md)

## Similarity

```mermaid
quadrantChart
    title FileUpload.Dropzone
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FileUpload.Dropzone: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogClose: [0.49, 0.29]
    ToolbarButton: [0.49, 0.36]
    TooltipTrigger: [0.47, 0.37]
    AccordionTrigger: [0.47, 0.30]
    ToggleGroupItem: [0.44, 0.37]
    ToolbarGroupItem: [0.44, 0.37]
    PaginationNextButton: [0.44, 0.30]
    PaginationPrevButton: [0.44, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can be marked invalid, take drag and drop and be required. Only DialogClose can appear only sometimes, and has room for content. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can be marked invalid, take drag and drop and be required. Only ToolbarButton can appear only sometimes, and has room for content. |
| [TooltipTrigger](../rhodist-pilot-bits-ui/bits-ui-tooltiptrigger.md) | bits-ui | Svelte | 71.4 | Both are buttons. Both have a button that can carry a description, take focus, be disabled and show content. | Only this one has a button that can be marked invalid, take drag and drop and be required. Only TooltipTrigger can appear only sometimes, and has a button that can react to hover and react to focus. |
| [AccordionTrigger](../rhodist-pilot-bits-ui/bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can be marked invalid, take drag and drop and be required. Only AccordionTrigger can appear only sometimes, has a button that can open and close, and has room for content. |
| [ToggleGroupItem](../rhodist-pilot-bits-ui/bits-ui-togglegroupitem.md) | bits-ui | Svelte | 71.7 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can be marked invalid, take drag and drop and be required. Only ToggleGroupItem can appear only sometimes, and has a button that can be on or off and stay pressed. |
| [ToolbarGroupItem](../rhodist-pilot-bits-ui/bits-ui-toolbargroupitem.md) | bits-ui | Svelte | 71.7 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can be marked invalid, take drag and drop and be required. Only ToolbarGroupItem can appear only sometimes, and has a button that can be on or off and stay pressed. |
| [PaginationNextButton](../rhodist-pilot-bits-ui/bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only this one has a button that can be marked invalid, take drag and drop and be required. Only PaginationNextButton can appear only sometimes, and has room for content. |
| [PaginationPrevButton](../rhodist-pilot-bits-ui/bits-ui-paginationprevbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only this one has a button that can be marked invalid, take drag and drop and be required. Only PaginationPrevButton can appear only sometimes, and has room for content. |
