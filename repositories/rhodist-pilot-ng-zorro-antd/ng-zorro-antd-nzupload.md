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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzType, nzLimit, nzSize, nzFileType, nzAccept, nzAction, nzDirectory, nzOpenFileDialogOnClick, nzBeforeUpload, nzCustomRequest, nzData, nzFilter, nzFileList, nzDisabled, nzHeaders, nzListType, nzMultiple, nzName, nzShowUploadList, nzShowButton, nzWithCredentials, nzRemove, nzPreview, nzPreviewFile, nzPreviewIsImage, nzDownload, nzIconRender, nzFileListRender, nzMaxCount, onNzChange, onNzFileListChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 13 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input count.** The component takes 32 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: nzPreview (event), nzDownload (event). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzLimit, nzSize, nzDirectory, nzOpenFileDialogOnClick, nzDisabled, nzMultiple, nzName, nzShowButton, nzWithCredentials. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 223757 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 34677 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 12.2 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 357 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
