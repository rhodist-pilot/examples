---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/menu/multiple-elements.tsx
framework: React
written or installed: written
owner: none
score: 52.28
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - form integration
  - no known vulnerabilities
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
rhodist version: source-28849daf2d67
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 16 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dropdown"] --> c["Home"]
  p1["Menu"] --> c
  p2["Menu.Button"] --> c
  p3["Menu.Item"] --> c
  p4["Menu.Items"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.44, 0.51]
    Home · playground-react: [0.44, 0.48]
    Home · playground-react: [0.40, 0.47]
    Home · playground-react: [0.40, 0.47]
    Home · playground-react: [0.38, 0.42]
    DialogDemo: [0.36, 0.61]
    AccordionDemoCheckoutSteps: [0.34, 0.66]
    Searchbar: [0.34, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) | playground-react | React | 52.7 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one has a text field that can show a hint. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) | playground-react | React | 51.2 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one has a text field that can show a hint. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md) | playground-react | React | 50.6 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one has a text field that can show a hint. Only Home · playground-react can appear elsewhere on the page and appear only sometimes. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) | playground-react | React | 50.6 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one has a text field that can show a hint. Only Home · playground-react can appear elsewhere on the page and appear only sometimes. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) | playground-react | React | 47.2 | Both are text fields. Both have a text field that can show a hint, and have an icon in text. | Only this one has a link that can be disabled and go somewhere. Only Home · playground-react can be read-only and appear elsewhere on the page, and has text that can show content. |
| [DialogDemo](../rhodist-pilot-bits-ui/docs-dialogdemo.md) | docs | Svelte | 58.7 | Both are text fields. Both have a text field that can show a hint, and have text. | Only this one has a link that can be disabled and go somewhere. Only DialogDemo has a text field that can work in a form. |
| [AccordionDemoCheckoutSteps](../rhodist-pilot-bits-ui/docs-accordiondemocheckoutsteps.md) | docs | Svelte | 61.8 | Both are text fields. Both can show content, have a text field that can show a hint, and have text. | Only this one has a link that can be disabled and go somewhere. Only AccordionDemoCheckoutSteps has a text field that can work in a form, has text that can show content, and has a heading. |
| [Searchbar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-searchbar.md) | ng-zorro-antd | Angular | 66.9 | Both are text fields. Both have a text field that can show a hint. | Only this one has a link that can be disabled and go somewhere. Only Searchbar has a text field that can react to focus. |
