---
name: Meta
repository: rhodist-pilot/ant-design
source: components/list/Item.tsx
framework: React
written or installed: written
owner: none
score: 73.09
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Meta

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Meta
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Meta"]{1.0000, 0.7083, 0.2143, 0.5800, 0.5000, 0.9875, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: avatar, className, children, description, prefixCls, style, title. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 71482 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 308.5 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12307 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: avatar (slot), description (slot), title (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Meta
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Meta: [0.93, 0.50] radius: 8, color: #1a7f37
    Home: [0.59, 0.23]
    AccordionHeader · base-ui/react: [0.53, 0.65]
    AccordionHeader · radix-ui/react-accordion: [0.53, 0.50]
    AlertDialog.Title: [0.53, 0.53]
    AlertDialogTitle: [0.53, 0.50]
    Dialog.Title: [0.53, 0.53]
    DialogTitle · base-ui/react: [0.53, 0.62]
    DialogTitle · radix-ui/react-dialog: [0.53, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home](../rhodist-pilot-headlessui/playground-vue-home.md) | playground-vue | Vue | 57.0 | Both can appear only sometimes, and have a heading that can show content. | Only Home has room for content. Not found in this one: what it is for. |
| [AccordionHeader · @base-ui/react](../mui-base-ui/base-ui-react-accordionheader.md) | @base-ui/react | React | 82.3 | Both have a heading that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [AccordionHeader · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionheader.md) | @radix-ui/react-accordion | React | 72.9 | Both have a heading that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [AlertDialogTitle](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a heading that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [DialogTitle · @base-ui/react](../mui-base-ui/base-ui-react-dialogtitle.md) | @base-ui/react | React | 80.3 | Both have a heading that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [DialogTitle · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtitle.md) | @radix-ui/react-dialog | React | 74.2 | Both have a heading that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
