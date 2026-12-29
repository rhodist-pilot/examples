---
name: TooltipDemoDelayDuration
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/tooltip-demo-delay-duration.svelte
framework: Svelte
written or installed: written
owner: none
score: 54.91
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TooltipDemoDelayDuration

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipDemoDelayDuration
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TooltipDemoDelayDuration"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Dependency weight.** The component brings in 129.5 KB of code from outside its repository, mostly from tailwind-merge, @stackblitz/sdk, phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DemoContainer"] --> c["TooltipDemoDelayDuration"]
  p1["TooltipDemoCustom"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TooltipDemoDelayDuration
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipDemoDelayDuration: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuDemoNested: [0.59, 0.57]
    DropdownMenuDemoNested: [0.59, 0.57]
    MeterDemoCustom: [0.54, 0.66]
    ProgressDemoCustom: [0.54, 0.66]
    AccordionDemoCustom: [0.43, 0.61]
    AccordionDemoMultiple: [0.43, 0.61]
    AccordionDemoSingle: [0.43, 0.61]
    Breadcrumb.Separator: [0.38, 0.96]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuDemoNested](docs-contextmenudemonested.md) | docs | Svelte | 59.0 | Both can appear only sometimes, have an icon that can be hidden, and have text that can show content. | Not found in either: what it is for. |
| [DropdownMenuDemoNested](docs-dropdownmenudemonested.md) | docs | Svelte | 59.0 | Both can appear only sometimes, have an icon that can be hidden, and have text that can show content. | Not found in either: what it is for. |
| [MeterDemoCustom](docs-meterdemocustom.md) | docs | Svelte | 64.4 | Both can appear only sometimes, have an icon that can be hidden, and have text that can show content. | Not found in either: what it is for. |
| [ProgressDemoCustom](docs-progressdemocustom.md) | docs | Svelte | 64.4 | Both can appear only sometimes, have an icon that can be hidden, and have text that can show content. | Not found in either: what it is for. |
| [AccordionDemoCustom](docs-accordiondemocustom.md) | docs | Svelte | 61.5 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Only this one has text that can show content. Not found in either: what it is for. |
| [AccordionDemoMultiple](docs-accordiondemomultiple.md) | docs | Svelte | 61.5 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Only this one has text that can show content. Not found in either: what it is for. |
| [AccordionDemoSingle](docs-accordiondemosingle.md) | docs | Svelte | 61.5 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have text. | Only this one has text that can show content. Not found in either: what it is for. |
| [Breadcrumb.Separator](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-separator.md) | @spark-ui/components | React | 82.2 | Both can be hidden and appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon that can be hidden. Only Breadcrumb.Separator has an icon that can show content. Not found in this one: what it is for. Not found in Breadcrumb.Separator: what it is for and what it is made of. |
