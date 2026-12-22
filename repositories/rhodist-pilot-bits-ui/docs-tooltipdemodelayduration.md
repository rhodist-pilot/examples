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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Dependency weight.** The component delivers 129.5 KB of code from outside its repository, most of it from tailwind-merge, @stackblitz/sdk, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
