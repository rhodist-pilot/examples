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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, color, size, weight, mirrored. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
