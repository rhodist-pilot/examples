---
name: SelectDemoCustomAnchor
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/select-demo-custom-anchor.svelte
framework: Svelte
written or installed: written
owner: none
score: 58.39
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SelectDemoCustomAnchor

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectDemoCustomAnchor
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectDemoCustomAnchor"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Dependency weight.** The component brings in 140.2 KB of code from outside its repository, mostly from tailwind-merge, @stackblitz/sdk, phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DemoContainer"] --> c["SelectDemoCustomAnchor"]
  p1["SelectDemoCustom"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SelectDemoCustomAnchor
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectDemoCustomAnchor: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemoCustom: [0.45, 0.55]
    AccordionDemoMultiple: [0.45, 0.55]
    AccordionDemoSingle: [0.45, 0.55]
    CheckboxDemoCustom: [0.45, 0.62]
    DemoContainer: [0.45, 0.62]
    ScrollAreaDemoCustom: [0.45, 0.57]
    SwitchDemoCustom: [0.45, 0.64]
    CloseIcon: [0.44, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemoCustom](docs-accordiondemocustom.md) | docs | Svelte | 61.5 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustom: what it is for. |
| [AccordionDemoMultiple](docs-accordiondemomultiple.md) | docs | Svelte | 61.5 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoMultiple: what it is for. |
| [AccordionDemoSingle](docs-accordiondemosingle.md) | docs | Svelte | 61.5 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoSingle: what it is for. |
| [CheckboxDemoCustom](docs-checkboxdemocustom.md) | docs | Svelte | 65.9 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [DemoContainer](docs-democontainer.md) | docs | Svelte | 65.4 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in DemoContainer: what it is for. |
| [ScrollAreaDemoCustom](docs-scrollareademocustom.md) | docs | Svelte | 62.3 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in ScrollAreaDemoCustom: what it is for. |
| [SwitchDemoCustom](docs-switchdemocustom.md) | docs | Svelte | 66.7 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md) | svelte-sonner | Svelte | 76.9 | Both have an icon that can be hidden and draw a picture. | Only this one can appear only sometimes and show content. Not found in either: what it is for and what it is made of. |
