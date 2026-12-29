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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: depth, size, color, component. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 100.3 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 18.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: depth, size, component. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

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
