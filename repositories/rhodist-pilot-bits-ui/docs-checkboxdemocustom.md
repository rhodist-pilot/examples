---
name: CheckboxDemoCustom
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/checkbox-demo-custom.svelte
framework: Svelte
written or installed: written
owner: none
score: 62.73
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CheckboxDemoCustom

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxDemoCustom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CheckboxDemoCustom"]{1.0000, 0.7778, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.6667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, checked, ref, labelText. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 129.0 KB of code from outside its repository, most of it from tailwind-merge, @stackblitz/sdk, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Check"] --> c["CheckboxDemoCustom"]
  p1["Checkbox.Root"] --> c
  p2["DemoContainer"] --> c
  p3["Label.Root"] --> c
  p4["Minus"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CheckboxDemoCustom
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxDemoCustom: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemoCustom: [0.45, 0.48]
    AccordionDemoMultiple: [0.45, 0.48]
    AccordionDemoSingle: [0.45, 0.48]
    DemoContainer: [0.45, 0.54]
    ScrollAreaDemoCustom: [0.45, 0.49]
    SelectDemoCustomAnchor: [0.45, 0.43]
    SwitchDemoCustom: [0.45, 0.51]
    CloseIcon: [0.44, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemoCustom](docs-accordiondemocustom.md) | docs | Svelte | 61.5 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustom: what it is for. |
| [AccordionDemoMultiple](docs-accordiondemomultiple.md) | docs | Svelte | 61.5 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoMultiple: what it is for. |
| [AccordionDemoSingle](docs-accordiondemosingle.md) | docs | Svelte | 61.5 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoSingle: what it is for. |
| [DemoContainer](docs-democontainer.md) | docs | Svelte | 65.4 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in DemoContainer: what it is for. |
| [ScrollAreaDemoCustom](docs-scrollareademocustom.md) | docs | Svelte | 62.3 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for and what it is made of. Not found in ScrollAreaDemoCustom: what it is for. |
| [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) | docs | Svelte | 58.4 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [SwitchDemoCustom](docs-switchdemocustom.md) | docs | Svelte | 63.5 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md) | svelte-sonner | Svelte | 76.9 | Both have an icon that can be hidden and draw a picture. | Only this one can appear only sometimes and show content. Not found in either: what it is for and what it is made of. |
