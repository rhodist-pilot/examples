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
rhodist version: source-104857db1256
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

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Hardcoded values.** The styles contain 3 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._
- **Token fallbacks.** The styles have 1 design token reference with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._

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
