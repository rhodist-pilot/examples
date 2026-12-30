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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: items, value, ref. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Dependency weight.** The component brings in 126.8 KB of code from outside its repository, mostly from tailwind-merge, @stackblitz/sdk, phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
    CheckboxDemoCustom: [0.45, 0.57]
    SelectDemoCustomAnchor: [0.45, 0.45]
    SwitchDemoCustom: [0.45, 0.59]
    CloseIcon: [0.44, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemoMultiple](docs-accordiondemomultiple.md) | docs | Svelte | 61.5 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Not found in either: what it is for. |
| [AccordionDemoSingle](docs-accordiondemosingle.md) | docs | Svelte | 61.5 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Not found in either: what it is for. |
| [ContextMenuDemoNested](docs-contextmenudemonested.md) | docs | Svelte | 59.0 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Only ContextMenuDemoNested has text that can show content. Not found in either: what it is for. |
| [DropdownMenuDemoNested](docs-dropdownmenudemonested.md) | docs | Svelte | 59.0 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Only DropdownMenuDemoNested has text that can show content. Not found in either: what it is for. |
| [CheckboxDemoCustom](docs-checkboxdemocustom.md) | docs | Svelte | 65.9 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for. Not found in CheckboxDemoCustom: what it is for and what it is made of. |
| [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) | docs | Svelte | 58.4 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for. Not found in SelectDemoCustomAnchor: what it is for and what it is made of. |
| [SwitchDemoCustom](docs-switchdemocustom.md) | docs | Svelte | 66.7 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for. Not found in SwitchDemoCustom: what it is for and what it is made of. |
| [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md) | svelte-sonner | Svelte | 76.9 | Both have an icon that can be hidden and draw a picture. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. Not found in CloseIcon: what it is for and what it is made of. |
