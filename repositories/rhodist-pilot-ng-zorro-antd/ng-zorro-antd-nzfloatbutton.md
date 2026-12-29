---
name: NzFloatButton
repository: rhodist-pilot/ng-zorro-antd
source: components/float-button/float-button.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 68.93
findings:
  - accessibility tests
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - link name
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzFloatButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzFloatButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzFloatButton"]{0.5294, 1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzHref, nzTarget, nzType, nzIcon, nzDescription, nzShape, nzBadge, onNzOnClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Link names.** Some links have no name for screen readers to announce. Give every link text or a label that says where it goes. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 98.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 16.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-float-button-content"] --> c["NzFloatButton"]
  c --> u0["NzFloatButtonGroup"]
  c --> u1["NzFloatButtonTop"]
```

**Components built on NzFloatButton**

- [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md)
- [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md)

## Similarity

```mermaid
quadrantChart
    title NzFloatButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzFloatButton: [0.93, 0.50] radius: 8, color: #1a7f37
    NzFloatButtonTop: [0.64, 0.37]
    NzFloatButtonGroup: [0.58, 0.58]
    NzAnchorLink: [0.54, 0.61]
    Anchor.Link: [0.47, 0.63]
    ComponentMeta: [0.46, 0.25]
    Navigation: [0.44, 0.56]
    SidebarNavMainItems: [0.42, 0.42]
    SidebarNavItems: [0.42, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Not found in either: what it is for. |
| [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only NzFloatButtonGroup can react to hover. Not found in either: what it is for. |
| [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has a button that can show content and be pressed, and has text in a button. Only NzAnchorLink has room for content. Not found in this one: what it is for. |
| [Anchor.Link](../rhodist-pilot-ant-design/antd-anchor-link.md) | antd | React | 76.5 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has a button that can show content and be pressed, and has text that can show content. Only Anchor.Link has room for content. Not found in this one: what it is for. |
| [ComponentMeta](ng-zorro-antd-componentmeta.md) | ng-zorro-antd | Angular | 53.8 | Both have a link that can open somewhere else and go somewhere, have a button that can be pressed, and have text that can show content. | Only this one has a link that can be pressed and show content, and has a button that can show content. Not found in either: what it is for. |
| [Navigation](ng-zorro-antd-navigation.md) | ng-zorro-antd | Angular | 72.6 | Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one can carry a label, and has a link and a button. Only Navigation has a list in a list item, a link in a list item and a list item in a list. Not found in this one: what it is for. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link that can be pressed, and has a button that can show content and be pressed. Not found in this one: what it is for. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link that can be pressed, and has a button that can show content and be pressed. Only SidebarNavItems has text. Not found in either: what it is for. |
