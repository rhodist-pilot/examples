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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: listType, locale, items, icons, onPreview, onRemove, onDownload, previewFile, previewIsImage, iconRender. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 137.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 22.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 8.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 11 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 431 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `upload-list.component.ts:133`: Prefer String#startsWith over a regex with a caret.
  - `upload-list.component.ts:135`: Prefer String#startsWith over a regex with a caret.

#### Accessibility

- **Link names.** Some links have no name for screen readers to announce. Give every link text or a label that says where it goes. _Effort: small._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    ListItem: [0.44, 0.39]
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
| [ListItem](../rhodist-pilot-ant-design/antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.9 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only ListItem has text that can respond to keys and take focus, and has a link. Not found in either: what it is for. |
| [UploadList](../rhodist-pilot-ant-design/antd-uploadlist.md) | antd | React | 56.4 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only UploadList has text that can respond to keys and take focus, and has a link. Not found in either: what it is for. |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only SilentUploader can take drag and drop, and has text that can react to focus and respond to keys. Not found in this one: what it is for. |
| [Upload](../rhodist-pilot-ant-design/antd-upload.md) | antd | React | 82.5 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only Upload can take drag and drop, and has text that can react to focus and respond to keys. Not found in this one: what it is for. |
| [Upload.Dragger](../rhodist-pilot-ant-design/antd-upload-dragger.md) | antd | React | 76.8 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has a link that can download a file, and has a button that can carry a label and show content. Only Upload.Dragger can take drag and drop, and has text that can react to focus and respond to keys. Not found in this one: what it is for. |
| [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has a link that can download a file, has text that can be pressed, and has an image that can show an image or media. Only NzFloatButtonGroup can react to hover, and has text in a button. Not found in either: what it is for. |
| [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has a link that can download a file, has text that can be pressed, and has an image that can show an image or media. Only NzFloatButton has a link, text in a button and a button. Not found in either: what it is for. |
