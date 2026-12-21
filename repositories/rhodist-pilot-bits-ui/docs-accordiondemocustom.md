---
name: AccordionDemoCustom
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/accordion-demo-custom.svelte
framework: Svelte
written or installed: written
owner: none
score: 61.54
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# AccordionDemoCustom

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionDemoCustom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AccordionDemoCustom"]{1.0000, 0.7778, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.3334, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: items, value, ref. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Dependency weight.** The component delivers 126.8 KB of code from outside its repository, most of it from tailwind-merge, @stackblitz/sdk, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Accordion.Root"] --> c["AccordionDemoCustom"]
  p1["CustomAccordionItem"] --> c
  p2["DemoContainer"] --> c
  c --> u0["AccordionDemoMultiple"]
  c --> u1["AccordionDemoSingle"]
```

**Components built on AccordionDemoCustom**

- [AccordionDemoMultiple](docs-accordiondemomultiple.md)
- [AccordionDemoSingle](docs-accordiondemosingle.md)

## Similarity

```mermaid
quadrantChart
    title AccordionDemoCustom
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionDemoCustom: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemoMultiple: [0.50, 0.50]
    AccordionDemoSingle: [0.50, 0.50]
    ContextMenuDemoNested: [0.47, 0.46]
    DropdownMenuDemoNested: [0.47, 0.46]
    CheckboxDemoCustom: [0.45, 0.52]
    SelectDemoCustomAnchor: [0.45, 0.45]
    SwitchDemoCustom: [0.45, 0.53]
    CloseIcon: [0.44, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemoMultiple](docs-accordiondemomultiple.md) | docs | Svelte | 61.5 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Not found in either: what it is for. |
| [AccordionDemoSingle](docs-accordiondemosingle.md) | docs | Svelte | 61.5 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Not found in either: what it is for. |
| [ContextMenuDemoNested](docs-contextmenudemonested.md) | docs | Svelte | 59.0 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Only ContextMenuDemoNested has text that can show content. Not found in either: what it is for. |
| [DropdownMenuDemoNested](docs-dropdownmenudemonested.md) | docs | Svelte | 59.0 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Only DropdownMenuDemoNested has text that can show content. Not found in either: what it is for. |
| [CheckboxDemoCustom](docs-checkboxdemocustom.md) | docs | Svelte | 62.7 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for. Not found in CheckboxDemoCustom: what it is for and what it is made of. |
| [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) | docs | Svelte | 58.4 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for. Not found in SelectDemoCustomAnchor: what it is for and what it is made of. |
| [SwitchDemoCustom](docs-switchdemocustom.md) | docs | Svelte | 63.5 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for. Not found in SwitchDemoCustom: what it is for and what it is made of. |
| [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md) | svelte-sonner | Svelte | 76.9 | Both have an icon that can be hidden and draw a picture. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. Not found in CloseIcon: what it is for and what it is made of. |
