---
name: NIcon
repository: rhodist-pilot/naive-ui
source: src/icon/src/Icon.ts
framework: Vue
written or installed: written
author: 07akioni
score: 65.88
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NIcon"]{1.0000, 1.0000, 0.5500, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.2500, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: depth, size, color, component. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 17985 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: depth, size, component. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["NIcon"] --> u0["DropdownOption"]
  c --> u1["ThemeEditor"]
```

**Components built on NIcon**

- [DropdownOption](naive-ui-dropdownoption.md)
- [ThemeEditor](naive-ui-themeeditor.md)

## Similarity

```mermaid
quadrantChart
    title NIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    CellSignalNone: [0.42, 0.52]
    CellSignalNoneIcon: [0.42, 0.52]
    WifiNone: [0.42, 0.52]
    WifiNoneIcon: [0.42, 0.52]
    Acorn: [0.42, 0.52]
    AcornIcon: [0.42, 0.52]
    AddressBook: [0.42, 0.52]
    AddressBookIcon: [0.42, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CellSignalNone](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content, and have room for content in an image. | Only CellSignalNone has an image that can draw a picture. |
| [CellSignalNoneIcon](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content, and have room for content in an image. | Only CellSignalNoneIcon has an image that can draw a picture. |
| [WifiNone](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content, and have room for content in an image. | Only WifiNone has an image that can draw a picture. |
| [WifiNoneIcon](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content, and have room for content in an image. | Only WifiNoneIcon has an image that can draw a picture. |
| [Acorn](../haruaki07-phosphor-svelte/a/phosphor-svelte-acorn.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content, and have room for content in an image. | Only Acorn has an image that can draw a picture. |
| [AcornIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-acornicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content, and have room for content in an image. | Only AcornIcon has an image that can draw a picture. |
| [AddressBook](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbook.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content, and have room for content in an image. | Only AddressBook has an image that can draw a picture. |
| [AddressBookIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbookicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, have an image that can show content, and have room for content in an image. | Only AddressBookIcon has an image that can draw a picture. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
