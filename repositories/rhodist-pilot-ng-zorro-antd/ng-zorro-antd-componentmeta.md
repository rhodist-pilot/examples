---
name: ComponentMeta
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/component-meta/component-meta.component.ts
framework: Angular
written or installed: written
owner: none
score: 54.06
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few hardcoded values
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - spacing tokens
  - ssr compatibility
  - state coverage
  - test existence
  - text overflow handling
  - theme compatibility
  - translatable text
  - typography tokens
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComponentMeta

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComponentMeta
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ComponentMeta"]{1.0000, 0.1760, 0.8000, 0.0714, 0.0000, 1.0000, 0.9167, 1.0000, 0.4815, 0.0000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: name, language, description. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 3 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ComponentMeta
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComponentMeta: [0.93, 0.50] radius: 8, color: #1a7f37
    Card: [0.51, 0.71]
    Menu.LinkItem: [0.50, 0.97]
    SidebarNavMainItems: [0.48, 0.67]
    SidebarNavItems: [0.48, 0.67]
    CopyPageDropdown: [0.46, 0.67]
    NzFloatButton: [0.46, 0.75]
    NzFloatButtonTop: [0.46, 0.62]
    FooterItem: [0.45, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Card](../rhodist-pilot-spark-web/spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a button that can be pressed, and has text in a button. Only Card can appear only sometimes, and has a separator in a link and room for content in a link. Not found in this one: what it is for. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a button that can be pressed, and has text in a button. Only Menu.LinkItem can appear only sometimes, and has an icon in a link and room for content in text. Not found in this one: what it is for. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a button that can be pressed, and has text in a button. Only SidebarNavMainItems can appear only sometimes, and has a link that can show content. Not found in this one: what it is for. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a button that can be pressed, and has text in a button. Only SidebarNavItems can appear only sometimes, has a link that can show content, and has text. Not found in either: what it is for. |
| [CopyPageDropdown](../rhodist-pilot-bits-ui/docs-copypagedropdown.md) | docs | Svelte | 64.4 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only this one has a button that can be pressed, has text that can show content, and has text in a link. Not found in either: what it is for. |
| [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can open somewhere else and go somewhere, have a button that can be pressed, and have text that can show content. | Only NzFloatButton has a link that can be pressed and show content, and has a button that can show content. Not found in either: what it is for. |
| [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both have a link that can open somewhere else and go somewhere, have a button that can be pressed, and have text that can show content. | Only NzFloatButtonTop has a link that can be pressed and show content, and has a button that can show content. Not found in either: what it is for. |
| [FooterItem](ng-zorro-antd-footeritem.md) | ng-zorro-antd | Angular | 68.2 | Both have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a button that can be pressed, and has text in a link and text in a button. Only FooterItem can appear only sometimes, has a link that can show content, and has text. Not found in either: what it is for. |
