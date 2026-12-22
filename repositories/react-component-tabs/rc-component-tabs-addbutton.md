---
name: AddButton
repository: react-component/tabs
source: es/TabNavList/AddButton.js
framework: React
written or installed: installed
author: yiminghe@gmail.com
score: 72.56
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - translatable text
  - tree shakability
very similar components:
  - Carousel.PageIndicator
component version: 2.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# AddButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AddButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AddButton"]{1.0000, 1.0000, 0.8000, 0.0000, 0.4524, 1.0000, 1.0000, 0.0000, 0.3333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, editable, locale, style. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.9 KB of code from outside its repository, most of it from @rc-component/util, is-mobile. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["AddButton"] --> u0["TabNavList"]
```

**Components built on AddButton**

- [TabNavList](rc-component-tabs-tabnavlist.md)

## Similarity

```mermaid
quadrantChart
    title AddButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AddButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Carousel.PageIndicator: [0.76, 0.68]
    CopyCodeButton: [0.71, 0.41]
    IconButton: [0.66, 0.32]
    NzModalClose: [0.62, 0.65]
    ToastAction: [0.62, 0.72]
    PaginationPage: [0.61, 0.42]
    SparkTextLink: [0.60, 0.68]
    PinInputTest: [0.58, 0.56]
```

The most similar is Carousel.PageIndicator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Carousel.PageIndicator](../rhodist-pilot-spark-web/spark-ui-components-carousel-pageindicator.md) | @spark-ui/components | React | 83.1 | Both are buttons. Both have a button that can carry a label, show content and be pressed. | Only this one can appear only sometimes. Only Carousel.PageIndicator has room for content in a button. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has a button that can show content. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both have a button that can carry a label, show content and be pressed. | Only this one can appear only sometimes. Only IconButton has a button that can be disabled. |
| [NzModalClose](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) | ng-zorro-antd | Angular | 81.6 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one can appear only sometimes, and has a button that can show content. Only NzModalClose has text in a button. |
| [ToastAction](../mui-base-ui/base-ui-react-toastaction.md) | @base-ui/react | React | 85.5 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can carry a label. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only PaginationPage has a button that can respond to keys, and has room for content in a button and room for content. |
| [SparkTextLink](../rhodist-pilot-spark-ios/sparkcomponenttextlink-sparktextlink.md) | SparkComponentTextLink | SwiftUI | 83.1 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has a button that can show content. Only SparkTextLink can be hidden, and has text in a button. |
| [PinInputTest](../rhodist-pilot-bits-ui/tests-pininputtest.md) | tests | Svelte | 76.2 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | This one is a button and PinInputTest is a main. Only PinInputTest has a button in a main. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
