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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **File size.** The component is 1022 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: ref, children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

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
