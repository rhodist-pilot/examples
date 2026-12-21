---
name: LinkSimpleHorizontalBreakIcon
repository: haruaki07/phosphor-svelte
source: lib/LinkSimpleHorizontalBreakIcon.svelte
framework: Svelte
written or installed: installed
author: haruaki07
score: 67.1
findings:
  - component description
  - element access
  - input defaults
  - input documentation
  - labels from page
  - null tolerance
  - translatable text
  - tree shakability
very similar components: none
component version: 3.1.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# LinkSimpleHorizontalBreakIcon

[← all components](../../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LinkSimpleHorizontalBreakIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["LinkSimpleHorizontalBreakIcon"]{0.7692, 1.0000, 0.6000, 0.0000, 0.6667, 1.0000, 1.0000, 0.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, color, size, weight, mirrored. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title LinkSimpleHorizontalBreakIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LinkSimpleHorizontalBreakIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    CellSignalNone: [0.49, 0.50]
    CellSignalNoneIcon: [0.49, 0.50]
    WifiNone: [0.49, 0.50]
    WifiNoneIcon: [0.49, 0.50]
    Acorn: [0.49, 0.50]
    AcornIcon: [0.49, 0.50]
    AddressBook: [0.49, 0.50]
    AddressBookIcon: [0.49, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CellSignalNone](../c/phosphor-svelte-cellsignalnone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content and draw a picture, and have room for content in an image. | — |
| [CellSignalNoneIcon](../c/phosphor-svelte-cellsignalnoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content and draw a picture, and have room for content in an image. | — |
| [WifiNone](../w/phosphor-svelte-wifinone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content and draw a picture, and have room for content in an image. | — |
| [WifiNoneIcon](../w/phosphor-svelte-wifinoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content and draw a picture, and have room for content in an image. | — |
| [Acorn](../a/phosphor-svelte-acorn.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content and draw a picture, and have room for content in an image. | — |
| [AcornIcon](../a/phosphor-svelte-acornicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content and draw a picture, and have room for content in an image. | — |
| [AddressBook](../a/phosphor-svelte-addressbook.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content and draw a picture, and have room for content in an image. | — |
| [AddressBookIcon](../a/phosphor-svelte-addressbookicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content and draw a picture, and have room for content in an image. | — |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
