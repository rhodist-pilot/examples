---
name: ListboxLabel
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/listbox/listbox.ts
framework: Vue
written or installed: written
owner: none
score: 81.41
findings:
  - component description
  - edge case coverage
  - input documentation
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ListboxLabel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ListboxLabel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ListboxLabel"]{1.0000, 1.0000, 0.0714, 0.7800, 1.0000, 0.6322, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 36. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 724 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 46277 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7026 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ListboxLabel"] --> u0["Listbox"]
  c --> u1["MultipleElements"]
  c --> u2["MultiSelect"]
```

**Components built on ListboxLabel**

- [Listbox](playground-vue-listbox.md)
- [MultipleElements](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md)
- [MultiSelect](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md)

## Similarity

```mermaid
quadrantChart
    title ListboxLabel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ListboxLabel: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Action: [0.19, 0.48]
    AlertDialog.Cancel: [0.19, 0.48]
    AlertDialogAction: [0.19, 0.37]
    AlertDialogCancel: [0.19, 0.37]
    AlertDialogTest: [0.19, 0.41]
    Banner: [0.19, 0.20]
    BaseAction: [0.19, 0.43]
    Button: [0.19, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialogCancel](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialogTest](../rhodist-pilot-bits-ui/tests-alertdialogtest.md) | tests | Svelte | 76.0 | Both can be pressed and show content. | Only AlertDialogTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both can be pressed and show content. | Not found in either: what it is for. |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both can be pressed and show content. | Only BaseAction has room for content in a button. Not found in this one: what it is for. |
| [Button](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 87.0 | Both can be pressed and show content. | Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
