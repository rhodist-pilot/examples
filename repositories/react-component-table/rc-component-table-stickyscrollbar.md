---
name: StickyScrollBar
repository: react-component/table
source: es/stickyScrollBar.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, afc163@gmail.com
score: 69.21
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input documentation
  - simple functions
  - ssr compatibility
  - style overrides
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# StickyScrollBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title StickyScrollBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["StickyScrollBar"]{1.0000, 1.0000, 0.0000, 0.5238, 0.8250, 1.0000, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: scrollBodyRef, onScroll, offsetScroll, container, direction. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 53.2 KB of code from outside its repository, most of it from @rc-component/util, react-is, @rc-component/context. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `stickyScrollBar.js:52`: Unsafe usage of optional chaining
  - `stickyScrollBar.js:109`: React Hook useEffect has missing dependencies: 'onMouseMove', and 'checkScrollBarVisible'
  - `stickyScrollBar.js:119`: React Hook useEffect has missing dependencies: 'scrollBodyRef', and 'checkScrollBarVisible'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title StickyScrollBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    StickyScrollBar: [0.93, 0.50] radius: 8, color: #1a7f37
    CodeSyntaxView: [0.30, 0.57]
    ConditionalPortal: [0.30, 0.32]
    Page: [0.30, 0.03]
    ParentOutroTest: [0.30, 0.60]
    SparkButton: [0.30, 0.64]
    TooltipTriggerTeardownTest: [0.30, 0.57]
    AccordionMultiTestControlled: [0.30, 0.64]
    AccordionSingleTestControlled: [0.30, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CodeSyntaxView](../rhodist-pilot-spark-ios/sparkdemo-codesyntaxview.md) | SparkDemo | SwiftUI | 73.3 | Both can be pressed and appear only sometimes. | Only CodeSyntaxView has a scrolling area in a list, text in a scrolling area and a scrolling area in a navigation. Not found in this one: what it is for. |
| [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) | @repo/ssr-testing | React | 58.3 | Both can be pressed and appear only sometimes. | Not found in either: what it is for. |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) | @repo/ssr-testing | React | 39.3 | Both can be pressed and appear only sometimes. | Not found in either: what it is for. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both can be pressed and appear only sometimes. | Not found in this one: what it is for. |
| [SparkButton](../rhodist-pilot-spark-ios/sparkcomponentbutton-sparkbutton.md) | SparkComponentButton | SwiftUI | 77.5 | Both can be pressed and appear only sometimes. | Not found in either: what it is for. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both can be pressed and appear only sometimes. | Not found in this one: what it is for. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can be pressed and appear only sometimes. | Only AccordionMultiTestControlled can show content. Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can be pressed and appear only sometimes. | Only AccordionSingleTestControlled can show content. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
