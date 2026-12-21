---
name: ComponentMeta
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/component-meta/component-meta.component.ts
framework: Angular
written or installed: written
owner: none
score: 53.76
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
rhodist version: source-42e1f44fabbe
---

# ComponentMeta

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComponentMeta
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ComponentMeta"]{1.0000, 0.1760, 0.8000, 0.0714, 0.0000, 1.0000, 0.9167, 1.0000, 0.4074, 0.0000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: name, language, description. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (3 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ComponentMeta
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComponentMeta: [0.93, 0.50] radius: 8, color: #1a7f37
    Card: [0.51, 0.72]
    Menu.LinkItem: [0.50, 0.97]
    SidebarNavMainItems: [0.48, 0.67]
    SidebarNavItems: [0.48, 0.67]
    CopyPageDropdown: [0.46, 0.63]
    NzFloatButton: [0.46, 0.75]
    NzFloatButtonTop: [0.46, 0.63]
    FooterItem: [0.45, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Card](../rhodist-pilot-spark-web/spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a button that can be pressed, and has text in a button. Only Card can appear only sometimes, and has a separator in a link and room for content in a link. Not found in this one: what it is for. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a button that can be pressed, and has text in a button. Only Menu.LinkItem can appear only sometimes, and has an icon in a link and room for content in text. Not found in this one: what it is for. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a button that can be pressed, and has text in a button. Only SidebarNavMainItems can appear only sometimes, and has a link that can show content. Not found in this one: what it is for. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a button that can be pressed, and has text in a button. Only SidebarNavItems can appear only sometimes, has a link that can show content, and has text. Not found in either: what it is for. |
| [CopyPageDropdown](../rhodist-pilot-bits-ui/docs-copypagedropdown.md) | docs | Svelte | 61.6 | Both can show content, and have a link that can open somewhere else and go somewhere. | Only this one has a button that can be pressed, has text that can show content, and has text in a link. Not found in either: what it is for. |
| [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can open somewhere else and go somewhere, have a button that can be pressed, and have text that can show content. | Only NzFloatButton has a link that can be pressed and show content, and has a button that can show content. Not found in either: what it is for. |
| [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both have a link that can open somewhere else and go somewhere, have a button that can be pressed, and have text that can show content. | Only NzFloatButtonTop has a link that can be pressed and show content, and has a button that can show content. Not found in either: what it is for. |
| [FooterItem](ng-zorro-antd-footeritem.md) | ng-zorro-antd | Angular | 68.2 | Both have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a button that can be pressed, and has text in a link and text in a button. Only FooterItem can appear only sometimes, has a link that can show content, and has text. Not found in either: what it is for. |
