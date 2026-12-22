---
name: Callout
repository: rhodist-pilot/known-components
source: feature-vue-scss/src/Callout/Callout.vue
framework: Vue
written or installed: written
owner: none
score: 88.63
findings:
  - border tokens
  - color tokens
  - edge case coverage
  - few hardcoded values
  - interaction tests
  - spacing tokens
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - translatable text
  - visual regression baseline
very similar components: none
component version: 1.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Callout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Callout
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Callout"]{1.0000, 0.7341, 1.0000, 1.0000, 0.5692, 1.0000, 1.0000, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (3 found). Each one is a value that cannot respond to a token change. _Effort: small._
- **Token resolution safety.** 1 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Callout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Callout: [0.93, 0.50] radius: 8, color: #1a7f37
    NzBadgeSup: [0.36, 0.20]
    NzTreeNodeTitle: [0.36, 0.26]
    NzFloatButtonContent: [0.36, 0.29]
    NzBadge: [0.36, 0.24]
    Badge: [0.35, 0.44]
    PriceTag: [0.35, 0.12]
    DemoCodeContainer: [0.27, 0.06]
    DemoCodeTabs: [0.27, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzBadgeSup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbadgesup.md) | ng-zorro-antd | Angular | 70.7 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has a button in a note and room for content in a note. Not found in NzBadgeSup: what it is for. |
| [NzTreeNodeTitle](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) | ng-zorro-antd | Angular | 74.4 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has a button in a note and room for content in a note. Not found in NzTreeNodeTitle: what it is for. |
| [NzFloatButtonContent](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttoncontent.md) | ng-zorro-antd | Angular | 76.3 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has a button in a note and room for content in a note. Only NzFloatButtonContent has text. Not found in NzFloatButtonContent: what it is for. |
| [NzBadge](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbadge.md) | ng-zorro-antd | Angular | 72.8 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has a button in a note and room for content in a note. Only NzBadge has text and room for content. Not found in NzBadge: what it is for. |
| [Badge](../acmekit/sources-badge.md) | AcmeKit | UIKit | 85.3 | Both can carry a label, and have text that can show content. | Only this one can appear only sometimes, and has a button in a note and room for content in a note. Not found in Badge: what it is for. |
| [PriceTag](installed-pods-sources-storefront-pricetag.md) | rhodist-pilot/known-components | UIKit | 66.0 | Both can carry a label, and have text that can show content. | Only this one can appear only sometimes, and has a button in a note and room for content in a note. Not found in PriceTag: what it is for. |
| [DemoCodeContainer](../rhodist-pilot-bits-ui/docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can appear only sometimes, have a button that can carry a label, and have text that can show content. | Only this one has a note that can carry a label, and has a button in a note and room for content in a note. Only DemoCodeContainer has a button that can be pressed, and has text. Not found in DemoCodeContainer: what it is for. |
| [DemoCodeTabs](../rhodist-pilot-bits-ui/docs-democodetabs.md) | docs | Svelte | 66.5 | Both can appear only sometimes, have a button that can carry a label, and have text that can show content. | Only this one has a note that can carry a label, and has a button in a note and room for content in a note. Only DemoCodeTabs has a button that can be pressed, and has text. Not found in DemoCodeTabs: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
