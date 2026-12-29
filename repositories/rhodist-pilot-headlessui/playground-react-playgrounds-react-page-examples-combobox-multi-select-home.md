---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/combobox/multi-select.tsx
framework: React
written or installed: written
owner: none
score: 47.27
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - keyboard operability
  - no debug output
  - no known vulnerabilities
  - pluralization
  - semantic elements
  - small dependency tree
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

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Home"]{0.8077, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.8333, 0.3708, 0.4000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Combobox"] --> c["Home"]
  p1["Combobox.Button"] --> c
  p2["Combobox.Input"] --> c
  p3["Combobox.Label"] --> c
  p4["Combobox.Option"] --> c
  p5["Combobox.Options"] --> c
  p6["MultiPeopleList"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.74, 0.53]
    App: [0.45, 0.55]
    Form · naive-ui: [0.36, 0.75]
    Form · next: [0.35, 0.83]
    Form · base-ui/react: [0.34, 0.97]
    RadioGroupFormResetTest: [0.32, 0.97]
    MultiSelect: [0.30, 0.65]
    Form · radix-ui/react-form: [0.30, 0.94]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md) | playground-react | React | 48.9 | Both are forms. Both can be read-only and appear elsewhere on the page, have an icon that can be pressed, and have a form that can submit a form. | — |
| [App](playground-react-playgrounds-react-page-examples-combinations-form-app.md) | playground-react | React | 50.4 | Both are forms. Both can be read-only and appear elsewhere on the page, have a form that can submit a form, and have text that can show content. | Only this one has an icon that can be pressed, and has room for content in a form. Only App has a link that can open somewhere else and go somewhere, and has a link in a group. |
| [Form · naive-ui](../rhodist-pilot-naive-ui/naive-ui-form.md) | naive-ui | Vue | 62.5 | Both are forms. Both can show content, have a form that can submit a form, and have room for content in a form. | Only this one can be read-only and appear elsewhere on the page, and has an icon that can be pressed. Only Form · naive-ui has a form that can show content. |
| [Form · next](../vercel-next-js/next-form.md) | next | React | 67.2 | Both are forms. Both can appear only sometimes and show content, and have a form that can submit a form. | Only this one can be read-only and appear elsewhere on the page, and has an icon that can be pressed. Only Form · next has a form that can show content. |
| [Form · @base-ui/react](../mui-base-ui/base-ui-react-form.md) | @base-ui/react | React | 79.6 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one can be read-only and appear elsewhere on the page, and has an icon that can be pressed. Only Form · @base-ui/react has a form that can show content. |
| [RadioGroupFormResetTest](../rhodist-pilot-bits-ui/tests-radiogroupformresettest.md) | tests | Svelte | 75.6 | Both are forms. Both can be pressed, have text that can show content, and have a button in a form and text in a form. | Only this one can be read-only, has an icon that can be pressed, and has a form that can submit a form. Only RadioGroupFormResetTest has a button that can be pressed. |
| [MultiSelect](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md) | playground-vue | Vue | 56.5 | Both are forms. Both have an icon that can be pressed, have a form that can submit a form, have text that can show content, and have a button in a form. | Only this one can be read-only, appear elsewhere on the page and be hidden. Only MultiSelect has a list box that can track an active item, run in a set direction and respond to keys. |
| [Form · @radix-ui/react-form](../rhodist-pilot-primitives/radix-ui-react-form-form.md) | @radix-ui/react-form | React | 73.7 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one can be read-only and appear elsewhere on the page, and has an icon that can be pressed. Only Form · @radix-ui/react-form has a form that can reset a form and show content. |
