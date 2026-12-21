---
name: LinkSlottable
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/slot/client.tsx
framework: React
written or installed: written
owner: none
score: 55.54
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - no known vulnerabilities
  - spacing tokens
  - state coverage
  - test existence
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components:
  - LinkSlottable · @repo/ssr-testing
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# LinkSlottable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LinkSlottable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["LinkSlottable"]{1.0000, 0.2400, 1.0000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.3333, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: asChild. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (4 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Slot.Slottable"] --> c["LinkSlottable"]
  c --> u0["Page"]
```

**Components built on LinkSlottable**

- [Page](repo-ssr-testing-apps-ssr-testing-app-slot-page-page.md)

## Similarity

```mermaid
quadrantChart
    title LinkSlottable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LinkSlottable · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    LinkSlottable · repo/ssr-testing: [0.81, 0.50]
    SidebarSponsor: [0.70, 0.57]
    SidebarSponsorMobile: [0.70, 0.57]
    Link · repo/ssr-testing: [0.59, 0.52]
    Link · repo/ssr-testing: [0.59, 0.52]
    LinkBox.Link: [0.59, 0.89]
    TextLink: [0.58, 0.97]
    MenuLinkItem: [0.57, 0.97]
```

The most similar is LinkSlottable · @repo/ssr-testing. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LinkSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both are links. Both can show content, have a link that can go somewhere, and have text in a link. | — |
| [SidebarSponsor](../rhodist-pilot-bits-ui/docs-sidebarsponsor.md) | docs | Svelte | 59.9 | Both are links. Both have a link that can go somewhere, and have text in a link. | Only this one can show content. Only SidebarSponsor has an icon that can draw a picture, and has a heading in a link and an icon in a link. |
| [SidebarSponsorMobile](../rhodist-pilot-bits-ui/docs-sidebarsponsormobile.md) | docs | Svelte | 59.9 | Both are links. Both have a link that can go somewhere, and have text in a link. | Only this one can show content. Only SidebarSponsorMobile has an icon that can draw a picture, and has a heading in a link and an icon in a link. |
| [Link · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only Link · @repo/ssr-testing has a link that can show content. |
| [Link · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only Link · @repo/ssr-testing has a link that can show content. |
| [LinkBox.Link](../rhodist-pilot-spark-web/spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 79.2 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only LinkBox.Link has a link that can show content. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only TextLink has a link that can show content, and has room for content in a link. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only MenuLinkItem can appear only sometimes, and has a link that can show content. |
