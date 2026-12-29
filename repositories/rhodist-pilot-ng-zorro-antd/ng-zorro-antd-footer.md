---
name: Footer
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/footer/footer.component.ts
framework: Angular
written or installed: written
owner: none
score: 66.83
findings:
  - component description
  - composed content
  - edge case coverage
  - import hygiene
  - input documentation
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Footer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Footer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Footer"]{1.0000, 1.0000, 0.0714, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: colorHex, onColorChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["app-footer-item"] --> c["Footer"]
  c --> u0["App"]
```

**Components built on Footer**

- [App](ng-zorro-antd-app.md)

## Similarity

```mermaid
quadrantChart
    title Footer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Footer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCodeBox: [0.57, 0.40]
    A11yTextLink: [0.57, 0.30]
    SidebarNavMainItems: [0.54, 0.45]
    SidebarNavItems: [0.54, 0.45]
    FooterItem: [0.54, 0.52]
    A11yCard: [0.50, 0.38]
    NzAnchorLink: [0.48, 0.64]
    SiteHeader: [0.48, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzCodeBox](ng-zorro-antd-nzcodebox.md) | ng-zorro-antd | Angular | 60.7 | Both are regions. Both can carry a label, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only NzCodeBox can show an image or media, has text that can be pressed, and has an icon in text. |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both are regions. Both have a link that can show content and go somewhere, have text that can show content, and have text in a region. | Only this one can carry a label, and has a link that can open somewhere else. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | This one is a region and SidebarNavMainItems is a link. Only this one can carry a label, and has text in a region. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one can carry a label, and has text in a region. Only SidebarNavItems has a link and text. Not found in SidebarNavItems: what it is for. |
| [FooterItem](ng-zorro-antd-footeritem.md) | ng-zorro-antd | Angular | 68.2 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one can carry a label, and has text in a region. Only FooterItem has a link, text and room for content. Not found in FooterItem: what it is for. |
| [A11yCard](../rhodist-pilot-spark-web/spark-a11ycard.md) | spark | React | 59.7 | Both are regions. Both have a link that can show content and go somewhere, and have text in a region and a region. | Only this one can carry a label, has a link that can open somewhere else, and has text that can show content. |
| [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | This one is a region and NzAnchorLink is a link. Only this one has text in a region. Only NzAnchorLink has a link that can be pressed, and has room for content. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both are regions. Both have a link that can show content and go somewhere, have text that can show content, and have text in a region. | Only this one can carry a label, and has a link that can open somewhere else. Only SiteHeader has a link that can be pressed, has a heading that can show content, and has an icon that can draw a picture. |
