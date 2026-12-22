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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 18 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 133.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
