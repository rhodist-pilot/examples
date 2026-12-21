---
name: NzUploadList
repository: rhodist-pilot/ng-zorro-antd
source: components/upload/upload-list.component.ts
framework: Angular
written or installed: written
owner: "@cipchk"
score: 72.7
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - link name
  - loading state handling
  - null tolerance
  - pluralization
  - semantic elements
  - small files
  - ssr compatibility
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzUploadList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzUploadList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzUploadList"]{0.9008, 1.0000, 0.9167, 0.0000, 0.6000, 0.5952, 0.8803, 1.0000, 0.8000, 0.4500, 0.3750, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: listType, locale, items, icons, onPreview, onRemove, onDownload, previewFile, previewIsImage, iconRender. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 137904 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 22032 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 8.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 11 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 431 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `upload-list.component.ts:133`: Prefer String#startsWith over a regex with a caret.
  - `upload-list.component.ts:135`: Prefer String#startsWith over a regex with a caret.

#### Accessibility

- **Link names.** Give every link a name assistive technology can announce, one that says where it goes: visible text, a labeling attribute, or a labeling relationship. _Effort: small._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-progress"] --> c["NzUploadList"]
  c --> u0["NzUpload"]
```

**Components built on NzUploadList**

- [NzUpload](ng-zorro-antd-nzupload.md)

## Similarity

```mermaid
quadrantChart
    title NzUploadList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzUploadList: [0.93, 0.50] radius: 8, color: #1a7f37
    NzUpload: [0.65, 0.33]
    ListItem: [0.44, 0.38]
    UploadList: [0.44, 0.23]
    SilentUploader: [0.42, 0.50]
    Upload: [0.42, 0.66]
    Upload.Dragger: [0.42, 0.57]
    NzFloatButtonGroup: [0.41, 0.52]
    NzFloatButton: [0.40, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzUpload](ng-zorro-antd-nzupload.md) | ng-zorro-antd | Angular | 62.8 | Both have a link that can download a file, carry a label, open somewhere else and be pressed. | Only NzUpload can take drag and drop, and has room for content. Not found in either: what it is for. |
| [ListItem](../rhodist-pilot-ant-design/antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.6 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only ListItem has text that can respond to keys and take focus, and has a link. Not found in either: what it is for. |
| [UploadList](../rhodist-pilot-ant-design/antd-uploadlist.md) | antd | React | 56.4 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only UploadList has text that can respond to keys and take focus, and has a link. Not found in either: what it is for. |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only SilentUploader can take drag and drop, and has text that can react to focus and respond to keys. Not found in this one: what it is for. |
| [Upload](../rhodist-pilot-ant-design/antd-upload.md) | antd | React | 82.5 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only Upload can take drag and drop, and has text that can react to focus and respond to keys. Not found in this one: what it is for. |
| [Upload.Dragger](../rhodist-pilot-ant-design/antd-upload-dragger.md) | antd | React | 76.8 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only Upload.Dragger can take drag and drop, and has text that can react to focus and respond to keys. Not found in this one: what it is for. |
| [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has a link that can download a file, has text that can be pressed, and has an image that can show an image or media. Only NzFloatButtonGroup can react to hover, and has text in a button. Not found in either: what it is for. |
| [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has a link that can download a file, has text that can be pressed, and has an image that can show an image or media. Only NzFloatButton has a link, text in a button and a button. Not found in either: what it is for. |
