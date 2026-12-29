---
name: NzUpload
repository: rhodist-pilot/ng-zorro-antd
source: components/upload/upload.component.ts
framework: Angular
written or installed: written
owner: "@cipchk"
score: 62.8
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzUpload

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzUpload
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzUpload"]{1.0000, 0.5789, 0.0000, 0.6000, 0.5952, 0.8883, 1.0000, 0.0000, 0.2375, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzId, nzType, nzLimit, nzSize, nzFileType, nzAccept, nzAction, nzDirectory, nzOpenFileDialogOnClick, nzBeforeUpload, nzCustomRequest, nzData, nzFilter, nzFileList, nzDisabled, nzHeaders, nzListType, nzMultiple, nzName, nzShowUploadList, nzShowButton, nzWithCredentials, nzRemove, nzPreview, nzPreviewFile, nzPreviewIsImage, nzDownload, nzIconRender, nzFileListRender, nzMaxCount, onNzChange, onNzFileListChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 13 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input count.** The component takes 32 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: nzPreview (event), nzDownload (event). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzLimit, nzSize, nzDirectory, nzOpenFileDialogOnClick, nzDisabled, nzMultiple, nzName, nzShowButton, nzWithCredentials. Add a type to each one. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 223.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 34.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 12.2 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 357 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-upload-list"] --> c["NzUpload"]
```

## Similarity

```mermaid
quadrantChart
    title NzUpload
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzUpload: [0.93, 0.50] radius: 8, color: #1a7f37
    NzUploadList: [0.65, 0.67]
    SilentUploader: [0.43, 0.66]
    Upload: [0.43, 0.83]
    Upload.Dragger: [0.43, 0.73]
    ListItem: [0.43, 0.55]
    UploadList: [0.43, 0.39]
    NzFloatButton: [0.37, 0.60]
    NzFloatButtonTop: [0.37, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzUploadList](ng-zorro-antd-nzuploadlist.md) | ng-zorro-antd | Angular | 72.7 | Both have a link that can download a file, carry a label, open somewhere else and be pressed. | Only this one can take drag and drop, and has room for content. Not found in either: what it is for. |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both can take drag and drop, and have a link that can carry a label, open somewhere else and be pressed. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only SilentUploader has text that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
| [Upload](../rhodist-pilot-ant-design/antd-upload.md) | antd | React | 82.5 | Both can take drag and drop, and have a link that can carry a label, open somewhere else and be pressed. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only Upload has text that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
| [Upload.Dragger](../rhodist-pilot-ant-design/antd-upload-dragger.md) | antd | React | 76.8 | Both can take drag and drop, and have a link that can carry a label, open somewhere else and be pressed. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only Upload.Dragger has text that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
| [ListItem](../rhodist-pilot-ant-design/antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.6 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one can take drag and drop, has a link that can download a file, and has a button that can carry a label. Only ListItem has text that can respond to keys and take focus. Not found in either: what it is for. |
| [UploadList](../rhodist-pilot-ant-design/antd-uploadlist.md) | antd | React | 56.4 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one can take drag and drop, has a link that can download a file, and has a button that can carry a label. Only UploadList has text that can respond to keys and take focus. Not found in either: what it is for. |
| [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one can take drag and drop, has a link that can download a file, and has text that can be pressed. Only NzFloatButton has text in a button. Not found in either: what it is for. |
| [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one can take drag and drop, has a link that can download a file, and has text that can be pressed. Only NzFloatButtonTop has text in a button. Not found in either: what it is for. |
