---
name: DemoContainer
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demo-container.svelte
framework: Svelte
written or installed: written
owner: none
score: 65.42
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DemoContainer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DemoContainer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DemoContainer"]{1.0000, 0.7500, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: align, size, class, name, componentName, wrapperClass, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 124.3 KB of code from outside its repository, most of it from tailwind-merge, @stackblitz/sdk, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["OpenInStackblitz"] --> c["DemoContainer"]
  c --> u0["AccordionDemoCustom"]
  c --> u1["CheckboxDemoCustom"]
  c --> u2["ComponentPreview"]
  c --> u3["MeterDemoCustom"]
  c --> u4["ProgressDemoCustom"]
  c --> u5["ScrollAreaDemoCustom"]
  c --> u6["SelectDemoCustomAnchor"]
  c --> u7["SwitchDemoCustom"]
  c --> u8["TooltipDemoDelayDuration"]
```

**Components built on DemoContainer**

- [AccordionDemoCustom](docs-accordiondemocustom.md)
- [CheckboxDemoCustom](docs-checkboxdemocustom.md)
- [ComponentPreview](docs-componentpreview.md)
- [MeterDemoCustom](docs-meterdemocustom.md)
- [ProgressDemoCustom](docs-progressdemocustom.md)
- [ScrollAreaDemoCustom](docs-scrollareademocustom.md)
- [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md)
- [SwitchDemoCustom](docs-switchdemocustom.md)
- [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md)

## Similarity

```mermaid
quadrantChart
    title DemoContainer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DemoContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxDemoCustom: [0.45, 0.46]
    SelectDemoCustomAnchor: [0.45, 0.38]
    SwitchDemoCustom: [0.45, 0.47]
    CloseIcon: [0.44, 0.69]
    ScrollAreaDemoCustom: [0.40, 0.45]
    PasswordToggleFieldIcon: [0.38, 0.56]
    AcademicCapIcon · heroicons/react: [0.38, 0.81]
    AcademicCapIcon · heroicons/react: [0.38, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxDemoCustom](docs-checkboxdemocustom.md) | docs | Svelte | 62.7 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for. Not found in CheckboxDemoCustom: what it is for and what it is made of. |
| [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) | docs | Svelte | 58.4 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for. Not found in SelectDemoCustomAnchor: what it is for and what it is made of. |
| [SwitchDemoCustom](docs-switchdemocustom.md) | docs | Svelte | 63.5 | Both can appear only sometimes and show content, and have an icon that can be hidden and draw a picture. | Not found in this one: what it is for. Not found in SwitchDemoCustom: what it is for and what it is made of. |
| [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md) | svelte-sonner | Svelte | 76.9 | Both have an icon that can be hidden and draw a picture. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. Not found in CloseIcon: what it is for and what it is made of. |
| [ScrollAreaDemoCustom](docs-scrollareademocustom.md) | docs | Svelte | 62.3 | Both can appear only sometimes, have an icon that can be hidden and draw a picture, and have room for content. | Only ScrollAreaDemoCustom has a heading and text. Not found in either: what it is for. |
| [PasswordToggleFieldIcon](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldicon.md) | @radix-ui/react-password-toggle-field | React | 69.2 | Both can show content, and have an icon that can be hidden. | Only this one can appear only sometimes, and has an icon that can draw a picture. Only PasswordToggleFieldIcon has an icon that can show content. Not found in this one: what it is for. Not found in PasswordToggleFieldIcon: what it is for and what it is made of. |
| [AcademicCapIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-academiccapicon-academiccapicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. Not found in AcademicCapIcon · @heroicons/react: what it is for and what it is made of. |
| [AcademicCapIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-academiccapicon-academiccapicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. Not found in AcademicCapIcon · @heroicons/react: what it is for and what it is made of. |
