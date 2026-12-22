---
name: NzFloatButtonTop
repository: rhodist-pilot/ng-zorro-antd
source: components/float-button/float-button-top.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 61.27
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - keyboard operability
  - loading state handling
  - null tolerance
  - semantic elements
  - ssr compatibility
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzFloatButtonTop

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzFloatButtonTop
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzFloatButtonTop"]{0.3333, 1.0000, 0.9667, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.4546, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzVisibilityHeight, nzHref, nzType, nzShape, nzIcon, nzDescription, nzTemplate, nzTarget, nzDuration, nzBadge, onNzOnClick. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 119955 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19238 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 9.5 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 9 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-float-button"] --> c["NzFloatButtonTop"]
```

## Similarity

```mermaid
quadrantChart
    title NzFloatButtonTop
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzFloatButtonTop: [0.93, 0.50] radius: 8, color: #1a7f37
    NzFloatButton: [0.64, 0.63]
    NzFloatButtonGroup: [0.58, 0.71]
    NzAnchorLink: [0.54, 0.73]
    Anchor.Link: [0.47, 0.75]
    ComponentMeta: [0.46, 0.37]
    Navigation: [0.44, 0.69]
    SidebarNavMainItems: [0.42, 0.55]
    SidebarNavItems: [0.42, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Not found in either: what it is for. |
| [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only NzFloatButtonGroup can react to hover. Not found in either: what it is for. |
| [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has a button that can show content and be pressed, and has text in a button. Only NzAnchorLink has room for content. Not found in this one: what it is for. |
| [Anchor.Link](../rhodist-pilot-ant-design/antd-anchor-link.md) | antd | React | 76.5 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has a button that can show content and be pressed, and has text that can show content. Only Anchor.Link has room for content. Not found in this one: what it is for. |
| [ComponentMeta](ng-zorro-antd-componentmeta.md) | ng-zorro-antd | Angular | 53.8 | Both have a link that can open somewhere else and go somewhere, have a button that can be pressed, and have text that can show content. | Only this one has a link that can be pressed and show content, and has a button that can show content. Not found in either: what it is for. |
| [Navigation](ng-zorro-antd-navigation.md) | ng-zorro-antd | Angular | 72.6 | Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one can carry a label, and has a link and a button. Only Navigation has a list in a list item, a link in a list item and a list item in a list. Not found in this one: what it is for. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link that can be pressed, and has a button that can show content and be pressed. Not found in this one: what it is for. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link that can be pressed, and has a button that can show content and be pressed. Only SidebarNavItems has text. Not found in either: what it is for. |
