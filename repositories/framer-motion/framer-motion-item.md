---
name: Item
repository: framer/motion
source: dist/es/components/Reorder/Item.mjs
framework: React
written or installed: installed
author: Framer
score: 80.38
findings:
  - component description
  - composed content
  - few runtime dependencies
  - simple functions
  - style overrides
very similar components: none
component version: 6.5.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Composition & Integration"], a8["Security"]
  curve c["Item"]{1.0000, 1.0000, 0.0000, 0.7857, 0.9750, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 221811 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 31621 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 66.8 KB of code from outside its repository, most of it from popmotion, tslib, style-value-types. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `Item.mjs:32`: React Hook useEffect has missing dependencies: 'registerItem', and 'value'
  - `Item.mjs:36`: Expected expression to be used
  - `Item.mjs:38`: Expected expression to be used
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Item: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.37]
    Affix: [0.14, 0.26]
    Ai: [0.14, 0.61]
    AlertDescription: [0.14, 0.08]
    AlertDialog: [0.14, 0.34]
    AlertDialog.Body: [0.14, 0.47]
    AlertDialogProvider: [0.14, 0.56]
    AnimatedButtons: [0.14, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](../rhodist-pilot-spark-web/spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](../rhodist-pilot-spark-web/spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
