---
name: ProvidePlatformTextContextMenuToolbar
repository: compose/foundation
source: androidMain/androidx/compose/foundation/text/contextmenu/internal/AndroidTextContextMenuToolbarProvider.android.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 71.65
findings:
  - component description
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - input naming
  - loading state handling
  - no dead code
  - simple functions
  - small files
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ProvidePlatformTextContextMenuToolbar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProvidePlatformTextContextMenuToolbar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["ProvidePlatformTextContextMenuToolbar"]{1.0000, 0.8333, 0.0000, 0.5714, 0.6286, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unused code.** The component contains 4 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 407 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ProvidePlatformTextContextMenuToolbar · not audited"] --> c["ProvidePlatformTextContextMenuToolbar · foundation"]
  c --> u0["ProvideDefaultPlatformTextContextMenuProviders"]
```

**Components built on ProvidePlatformTextContextMenuToolbar**

- [ProvideDefaultPlatformTextContextMenuProviders](foundation-providedefaultplatformtextcontextmenuproviders.md)

## Similarity

```mermaid
quadrantChart
    title ProvidePlatformTextContextMenuToolbar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProvidePlatformTextContextMenuToolbar: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.51]
    Affix: [0.14, 0.40]
    Ai: [0.14, 0.76]
    AlertDescription: [0.14, 0.23]
    AlertDialog: [0.14, 0.49]
    AlertDialog.Body: [0.14, 0.62]
    AlertDialogProvider: [0.14, 0.70]
    AnimatedButtons: [0.14, 0.35]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
