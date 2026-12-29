---
name: Page
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/select/page.tsx
framework: React
written or installed: written
owner: none
score: 53.05
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - no known vulnerabilities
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

# Page

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Page"]{1.0000, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.3750, 1.0000}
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

- **Translatable text.** The component has 18 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 133.1 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, tslib. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Select.Content"] --> c["Page"]
  p1["Select.Icon"] --> c
  p2["Select.Item"] --> c
  p3["Select.ItemIndicator"] --> c
  p4["Select.ItemText"] --> c
  p5["Select.Portal"] --> c
  p6["Select.Root"] --> c
  p7["Select.ScrollDownButton"] --> c
  p8["Select.ScrollUpButton"] --> c
  p9["Select.Trigger"] --> c
  p10["2 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    Form · base-ui/react: [0.14, 0.94]
    Form · radix-ui/react-form: [0.14, 0.84]
    Form · next: [0.14, 0.74]
    Form · naive-ui: [0.09, 0.66]
    RadioGroupFormResetTest: [0.06, 0.88]
    Home · playground-react: [0.04, 0.43]
    Home · playground-react: [0.03, 0.40]
    CheckboxExternalFormTest: [0.03, 0.91]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form · @base-ui/react](../mui-base-ui/base-ui-react-form.md) | @base-ui/react | React | 79.6 | Both have a form. | Only Form · @base-ui/react has a form that can show content and submit a form. Not found in this one: what it is for. |
| [Form · @radix-ui/react-form](radix-ui-react-form-form.md) | @radix-ui/react-form | React | 73.7 | Both have a form. | Only Form · @radix-ui/react-form has a form that can reset a form, show content and submit a form. Not found in this one: what it is for. |
| [Form · next](../vercel-next-js/next-form.md) | next | React | 67.2 | Both have a form. | Only Form · next can appear only sometimes, and has a form that can show content and submit a form. Not found in this one: what it is for. |
| [Form · naive-ui](../rhodist-pilot-naive-ui/naive-ui-form.md) | naive-ui | Vue | 62.5 | Both have a form. | Only Form · naive-ui has a form that can show content and submit a form, and has room for content in a form. Not found in this one: what it is for. |
| [RadioGroupFormResetTest](../rhodist-pilot-bits-ui/tests-radiogroupformresettest.md) | tests | Svelte | 75.6 | Both have a form. | Only RadioGroupFormResetTest has a button that can be pressed, has text that can show content, and has a button in a form. Not found in this one: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md) | playground-react | React | 48.9 | Both have a form. | Only Home · playground-react can be read-only, has an icon that can be pressed, and has a form that can submit a form. Not found in this one: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md) | playground-react | React | 47.3 | Both have a form. | Only Home · playground-react can be read-only, has an icon that can be pressed, and has a form that can submit a form. Not found in this one: what it is for. |
| [CheckboxExternalFormTest](../rhodist-pilot-bits-ui/tests-checkboxexternalformtest.md) | tests | Svelte | 77.5 | Both have a form. | Only this one has a form. Only CheckboxExternalFormTest has a form that can submit a form, and has a form in a main and a main. Not found in this one: what it is for. |
