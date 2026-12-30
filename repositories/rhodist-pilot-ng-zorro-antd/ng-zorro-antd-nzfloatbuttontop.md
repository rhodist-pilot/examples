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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzVisibilityHeight, nzHref, nzType, nzShape, nzIcon, nzDescription, nzTemplate, nzTarget, nzDuration, nzBadge, onNzOnClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 120.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 9.5 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 9 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    ComponentMeta: [0.46, 0.38]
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
| [ComponentMeta](ng-zorro-antd-componentmeta.md) | ng-zorro-antd | Angular | 54.1 | Both have a link that can open somewhere else and go somewhere, have a button that can be pressed, and have text that can show content. | Only this one has a link that can be pressed and show content, and has a button that can show content. Not found in either: what it is for. |
| [Navigation](ng-zorro-antd-navigation.md) | ng-zorro-antd | Angular | 72.6 | Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one can carry a label, and has a link and a button. Only Navigation has a list in a list item, a link in a list item and a list item in a list. Not found in this one: what it is for. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link that can be pressed, and has a button that can show content and be pressed. Not found in this one: what it is for. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link that can be pressed, and has a button that can show content and be pressed. Only SidebarNavItems has text. Not found in either: what it is for. |
