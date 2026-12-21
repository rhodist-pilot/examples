---
name: MenuLinkItem
repository: mui/base-ui
source: menu/link-item/MenuLinkItem.mjs
framework: React
written or installed: installed
author: MUI Team
score: 87.07
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components:
  - Link · @repo/ssr-testing
  - Link · @repo/ssr-testing
  - LinkBox.Link
  - RouterLinkStub
  - TextLink
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuLinkItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuLinkItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuLinkItem"]{1.0000, 1.0000, 0.8000, 0.9047, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 30970 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `MenuLinkItem.mjs:16`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuLinkItem.mjs:17`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuLinkItem.mjs:21`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["MenuLinkItemPlain"] --> c["MenuLinkItem"]
```

## Similarity

```mermaid
quadrantChart
    title MenuLinkItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuLinkItem: [0.93, 0.50] radius: 8, color: #1a7f37
    RouterLinkStub: [0.84, 0.30]
    Link · repo/ssr-testing: [0.80, 0.03]
    Link · repo/ssr-testing: [0.80, 0.03]
    LinkBox.Link: [0.80, 0.37]
    TextLink: [0.75, 0.44]
    Breadcrumb.Link: [0.67, 0.37]
    MobileLink: [0.60, 0.21]
    LinkSlottable: [0.57, 0.03]
```

The most similar is RouterLinkStub. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both are links. Both can appear only sometimes, and have a link that can show content and go somewhere. | — |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. |
| [LinkBox.Link](../rhodist-pilot-spark-web/spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 79.2 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. Only TextLink has room for content in a link. |
| [Breadcrumb.Link](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. Only Breadcrumb.Link has room for content in a link. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. Only MobileLink has a link that can be pressed, and has room for content in a link. |
| [LinkSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one can appear only sometimes, and has a link that can show content. Only LinkSlottable has text in a link. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
