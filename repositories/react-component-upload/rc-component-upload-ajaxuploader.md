---
name: AjaxUploader
repository: react-component/upload
source: es/AjaxUploader.js
framework: React
written or installed: installed
owner: none
score: 67.46
findings:
  - component description
  - composed content
  - element access
  - form integration
  - input documentation
  - loading state handling
  - required input defaults
  - small files
  - ssr compatibility
  - style overrides
  - tree shakability
  - typed inputs
very similar components:
  - Upload
component version: 1.1.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# AjaxUploader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AjaxUploader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AjaxUploader"]{1.0000, 1.0000, 0.2500, 0.0000, 0.6667, 0.9800, 1.0000, 1.0000, 0.3333, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: origin, parsedFile. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: origin, parsedFile. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'origin', 'parsedFile', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 27.7 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **File size.** The component is 372 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `AjaxUploader.js:1`: '\_extends' is a function.
  - `AjaxUploader.js:179`: Catch parameter 'e' is caught but never used.

### Impact

```mermaid
flowchart LR
  c["AjaxUploader"] --> u0["Upload"]
```

**Components built on AjaxUploader**

- [Upload](rc-component-upload-upload.md)

## Similarity

```mermaid
quadrantChart
    title AjaxUploader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AjaxUploader: [0.93, 0.50] radius: 8, color: #1a7f37
    Upload · rc-component/upload: [0.81, 0.55]
    FileUpload: [0.53, 0.71]
    Upload · naive-ui: [0.41, 0.45]
    NzUploadBtn: [0.34, 0.53]
    ThemeEditor: [0.21, 0.39]
    A11yFileUpload: [0.16, 0.23]
    NzCronExpressionInput: [0.07, 0.50]
    IconToggleButtonContrast: [0.07, 0.89]
```

The most similar is Upload · @rc-component/upload. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Upload · @rc-component/upload](rc-component-upload-upload.md) | @rc-component/upload | React | 70.6 | Both are file fields. Both have a file field that can be disabled, work in a form, take chosen kinds of file and take several choices. | — |
| [FileUpload](../rhodist-pilot-spark-web/spark-ui-components-fileupload.md) | @spark-ui/components | React | 80.2 | Both are file fields. Both have a file field that can be disabled, work in a form, take chosen kinds of file and take several choices. | Only FileUpload has a file field that can carry a description, take focus and be marked invalid. |
| [Upload · naive-ui](../rhodist-pilot-naive-ui/naive-ui-upload.md) | naive-ui | Vue | 64.2 | Both are file fields. Both can work in a form, and have a file field that can take chosen kinds of file, take several choices and change a value. | Only this one has a file field that can be disabled. Only Upload · naive-ui can scroll, has an image that can take drag and drop, and has text that can be disabled. |
| [NzUploadBtn](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzuploadbtn.md) | ng-zorro-antd | Angular | 69.5 | Both have a file field that can take chosen kinds of file, take several choices and change a value. | This one is a file field and NzUploadBtn is a button. Only this one has a file field that can be disabled and work in a form. Only NzUploadBtn has a button that can take drag and drop, respond to keys and take focus. |
| [ThemeEditor](../rhodist-pilot-naive-ui/naive-ui-themeeditor.md) | naive-ui | Vue | 60.7 | Both are file fields. Both can work in a form and be disabled, and have a file field that can change a value. | Only this one has a file field that can be disabled, take chosen kinds of file and take several choices. Only ThemeEditor has a text field that can scroll, set how many lines it shows and limit its length. |
| [A11yFileUpload](../rhodist-pilot-spark-web/spark-a11yfileupload.md) | spark | React | 51.4 | Both have a file field that can be disabled, work in a form, take chosen kinds of file and take several choices. | This one is a file field and A11yFileUpload is a region. Only A11yFileUpload has a file field that can carry a description and take focus, and has a button that can be marked invalid. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both can work in a form, change a value and be disabled. | This one is a file field and NzCronExpressionInput is a text field. Only this one can show content, and has a file field that can take chosen kinds of file and take several choices. Only NzCronExpressionInput has a text field that can react to focus and hold a value. |
| [IconToggleButtonContrast](../rhodist-pilot-spark-android/spark-icontogglebuttoncontrast.md) | spark | Jetpack Compose | 91.1 | Both can change a value, be disabled and show content. | Only this one has a file field that can work in a form, take chosen kinds of file and take several choices. Only IconToggleButtonContrast can be on or off, and has text in a tooltip. Not found in IconToggleButtonContrast: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
