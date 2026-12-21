---
name: FileUpload
repository: rhodist-pilot/spark-web
source: packages/components/src/file-upload/FileUpload.tsx
framework: React
written or installed: written
owner: none
score: 80.19
findings:
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - labels from page
  - null tolerance
  - pluralization
  - simple functions
  - small dependency tree
  - small files
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FileUpload

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FileUpload
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FileUpload"]{0.8125, 1.0000, 0.7606, 0.9583, 0.8308, 0.1667, 0.6875, 0.8819, 0.8000, 0.4265, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **File size.** The component is 1022 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, children, className. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FileUploadContext"] --> c["FileUpload"]
  c --> u0["A11yFileUpload"]
```

**Components built on FileUpload**

- [A11yFileUpload](spark-a11yfileupload.md)

## Similarity

```mermaid
quadrantChart
    title FileUpload
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FileUpload: [0.93, 0.50] radius: 8, color: #1a7f37
    AjaxUploader: [0.53, 0.29]
    Upload · rc-component/upload: [0.53, 0.34]
    Upload · naive-ui: [0.36, 0.23]
    A11yFileUpload: [0.31, 0.03]
    ThemeEditor: [0.23, 0.17]
    NzUploadBtn: [0.18, 0.32]
    DateRangeFieldInput: [0.12, 0.33]
    TimeRangeFieldInput: [0.12, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AjaxUploader](../react-component-upload/rc-component-upload-ajaxuploader.md) | @rc-component/upload | React | 67.5 | Both are file fields. Both have a file field that can be disabled, work in a form, take chosen kinds of file and take several choices. | Only this one has a file field that can carry a description, take focus and be marked invalid. |
| [Upload · @rc-component/upload](../react-component-upload/rc-component-upload-upload.md) | @rc-component/upload | React | 70.6 | Both are file fields. Both have a file field that can be disabled, work in a form, take chosen kinds of file and take several choices. | Only this one has a file field that can carry a description, take focus and be marked invalid. |
| [Upload · naive-ui](../rhodist-pilot-naive-ui/naive-ui-upload.md) | naive-ui | Vue | 64.2 | Both are file fields. Both can work in a form, and have a file field that can take chosen kinds of file, take several choices and change a value. | Only this one has a file field that can carry a description, take focus and be marked invalid. Only Upload · naive-ui can scroll, has an image that can take drag and drop, and has text that can be disabled. |
| [A11yFileUpload](spark-a11yfileupload.md) | spark | React | 51.4 | Both have a file field that can carry a description, take focus, be marked invalid and carry a label. | This one is a file field and A11yFileUpload is a region. Only this one has room for content. Only A11yFileUpload has a button that can be marked invalid, take drag and drop and be required. |
| [ThemeEditor](../rhodist-pilot-naive-ui/naive-ui-themeeditor.md) | naive-ui | Vue | 60.7 | Both are file fields. Both can be read-only, work in a form and be disabled, and have a file field that can change a value. | Only this one has a file field that can carry a description, be marked invalid and carry a label. Only ThemeEditor has a text field that can scroll, set how many lines it shows and limit its length. |
| [NzUploadBtn](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzuploadbtn.md) | ng-zorro-antd | Angular | 69.5 | Both can take focus, and have a file field that can take chosen kinds of file, take several choices and change a value. | This one is a file field and NzUploadBtn is a button. Only this one has a file field that can carry a description, be marked invalid and carry a label. Only NzUploadBtn has a button that can take drag and drop, respond to keys and show content. |
| [DateRangeFieldInput](../rhodist-pilot-bits-ui/bits-ui-daterangefieldinput.md) | bits-ui | Svelte | 70.2 | Both can carry a description, change a value, be disabled and take focus. | Only this one has a file field that can take focus, be marked invalid and be read-only. Only DateRangeFieldInput has a text field that can be hidden, and has a checkbox that can be hidden and hold a value. Not found in DateRangeFieldInput: what it is for. |
| [TimeRangeFieldInput](../rhodist-pilot-bits-ui/bits-ui-timerangefieldinput.md) | bits-ui | Svelte | 70.2 | Both can carry a description, change a value, be disabled and take focus. | Only this one has a file field that can take focus, be marked invalid and be read-only. Only TimeRangeFieldInput has a text field that can be hidden, and has a checkbox that can be hidden and hold a value. Not found in TimeRangeFieldInput: what it is for. |
