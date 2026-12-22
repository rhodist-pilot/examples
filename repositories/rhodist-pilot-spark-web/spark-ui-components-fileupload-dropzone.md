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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 32703 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, unstyled. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 23. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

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
