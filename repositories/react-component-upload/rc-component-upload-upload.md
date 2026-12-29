---
name: Upload
repository: react-component/upload
source: es/Upload.js
framework: React
written or installed: installed
owner: none
score: 70.57
findings:
  - component description
  - composed content
  - element access
  - style overrides
  - tree shakability
very similar components:
  - AjaxUploader
component version: 1.1.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Upload

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Upload
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["Upload"]{1.0000, 0.5000, 0.0000, 0.6667, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 17.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Upload.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["AjaxUpload"] --> c["Upload"]
```

## Similarity

```mermaid
quadrantChart
    title Upload
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Upload · rc-component/upload: [0.93, 0.50] radius: 8, color: #1a7f37
    AjaxUploader: [0.81, 0.45]
    FileUpload: [0.53, 0.66]
    Upload · naive-ui: [0.41, 0.39]
    NzUploadBtn: [0.34, 0.48]
    ThemeEditor: [0.21, 0.34]
    A11yFileUpload: [0.16, 0.18]
    NzCronExpressionInput: [0.07, 0.45]
    IconToggleButtonContrast: [0.07, 0.84]
```

The most similar is AjaxUploader. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AjaxUploader](rc-component-upload-ajaxuploader.md) | @rc-component/upload | React | 67.5 | Both are file fields. Both have a file field that can be disabled, work in a form, take chosen kinds of file and take several choices. | — |
| [FileUpload](../rhodist-pilot-spark-web/spark-ui-components-fileupload.md) | @spark-ui/components | React | 80.2 | Both are file fields. Both have a file field that can be disabled, work in a form, take chosen kinds of file and take several choices. | Only FileUpload has a file field that can carry a description, take focus and be marked invalid. |
| [Upload · naive-ui](../rhodist-pilot-naive-ui/naive-ui-upload.md) | naive-ui | Vue | 64.2 | Both are file fields. Both can work in a form, and have a file field that can take chosen kinds of file, take several choices and change a value. | Only this one has a file field that can be disabled. Only Upload · naive-ui can scroll, has an image that can take drag and drop, and has text that can be disabled. |
| [NzUploadBtn](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzuploadbtn.md) | ng-zorro-antd | Angular | 69.5 | Both have a file field that can take chosen kinds of file, take several choices and change a value. | This one is a file field and NzUploadBtn is a button. Only this one has a file field that can be disabled and work in a form. Only NzUploadBtn has a button that can take drag and drop, respond to keys and take focus. |
| [ThemeEditor](../rhodist-pilot-naive-ui/naive-ui-themeeditor.md) | naive-ui | Vue | 60.7 | Both are file fields. Both can work in a form and be disabled, and have a file field that can change a value. | Only this one has a file field that can be disabled, take chosen kinds of file and take several choices. Only ThemeEditor has a text field that can scroll, set how many lines it shows and limit its length. |
| [A11yFileUpload](../rhodist-pilot-spark-web/spark-a11yfileupload.md) | spark | React | 51.4 | Both have a file field that can be disabled, work in a form, take chosen kinds of file and take several choices. | This one is a file field and A11yFileUpload is a region. Only A11yFileUpload has a file field that can carry a description and take focus, and has a button that can be marked invalid. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both can work in a form, change a value and be disabled. | This one is a file field and NzCronExpressionInput is a text field. Only this one can show content, and has a file field that can take chosen kinds of file and take several choices. Only NzCronExpressionInput has a text field that can react to focus and hold a value. |
| [IconToggleButtonContrast](../rhodist-pilot-spark-android/spark-icontogglebuttoncontrast.md) | spark | Jetpack Compose | 91.1 | Both can change a value, be disabled and show content. | Only this one has a file field that can work in a form, take chosen kinds of file and take several choices. Only IconToggleButtonContrast can be on or off, and has text in a tooltip. Not found in IconToggleButtonContrast: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
