---
name: NzCodeBox
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/codebox/codebox.component.ts
framework: Angular
written or installed: written
owner: none
score: 60.7
findings:
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - link name
  - loading state handling
  - null tolerance
  - semantic elements
  - ssr compatibility
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzCodeBox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCodeBox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["NzCodeBox"]{0.3846, 1.0000, 0.8376, 0.0714, 0.0000, 1.0000, 0.9167, 1.0000, 1.0000, 0.4167, 0.6250, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzTitle, nzVersion, nzHref, nzLink, nzId, nzIframeHeight, nzComponentName, nzSelector, nzGenerateCommand, nzIframe, nzIframeSource. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Link names.** Some links have no name for screen readers to announce. Give every link text or a label that says where it goes. _Effort: small._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzComponentName, nzSelector, nzGenerateCommand. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 32.4 KB of code from outside its repository, mostly from @stackblitz/sdk, @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-highlight"] --> c["NzCodeBox"]
```

## Similarity

```mermaid
quadrantChart
    title NzCodeBox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCodeBox: [0.93, 0.50] radius: 8, color: #1a7f37
    Footer: [0.57, 0.60]
    Header: [0.46, 0.46]
    SiteHeader: [0.43, 0.47]
    DocPageHeader: [0.43, 0.51]
    NzAnchorLink: [0.38, 0.74]
    NzUploadList: [0.38, 0.70]
    ListItem: [0.37, 0.59]
    UploadList: [0.37, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Footer](ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both can carry a label, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one can show an image or media, has text that can be pressed, and has an icon in text. |
| [Header](ng-zorro-antd-header.md) | ng-zorro-antd | Angular | 58.5 | Both are regions. Both can show an image or media and carry a label, and have a link that can open somewhere else and go somewhere. | Only this one has text that can be pressed and show content. Only Header has a link that can be hidden and take focus, and has text that can be hidden. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both are regions. Both can be pressed, have a link that can go somewhere, have text that can show content, and have a link in a region. | Only this one can show an image or media, has a link that can open somewhere else, and has text that can be pressed. Only SiteHeader has room for content in a link. |
| [DocPageHeader](../rhodist-pilot-bits-ui/docs-docpageheader.md) | docs | Svelte | 61.6 | Both are regions. Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one can show an image or media and carry a label, and has text that can be pressed. Only DocPageHeader has a button that can react to hover and react to focus, and has text that can be hidden. |
| [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both can carry a label, have a link that can open somewhere else and go somewhere, and have text that can show content. | This one is a region and NzAnchorLink is a link. Only this one can show an image or media, and has text that can be pressed. Only NzAnchorLink has text in a link and room for content. |
| [NzUploadList](ng-zorro-antd-nzuploadlist.md) | ng-zorro-antd | Angular | 72.7 | Both can show an image or media, have a link that can open somewhere else and go somewhere, and have text that can be pressed. | Only this one has a link in a region and room for content in a region. Only NzUploadList has a link that can download a file, and has a link in text and an image in a link. Not found in NzUploadList: what it is for. |
| [ListItem](../rhodist-pilot-ant-design/antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.9 | Both can show an image or media, have a link that can open somewhere else and go somewhere, and have text that can be pressed. | Only this one has a link in a region and room for content in a region. Only ListItem has text that can respond to keys and take focus, and has a link in text. Not found in ListItem: what it is for. |
| [UploadList](../rhodist-pilot-ant-design/antd-uploadlist.md) | antd | React | 56.4 | Both can show an image or media, have a link that can open somewhere else and go somewhere, and have text that can be pressed. | Only this one has a link in a region and room for content in a region. Only UploadList has text that can respond to keys and take focus, and has a link in text. Not found in UploadList: what it is for. |
