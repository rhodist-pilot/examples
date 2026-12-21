---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/radio-group/radio-group.tsx
framework: React
written or installed: written
owner: none
score: 51.29
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - no known vulnerabilities
  - pluralization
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
rhodist version: source-42e1f44fabbe
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.3200, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RadioGroup"] --> c["Home"]
  p1["RadioGroup.Option"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    App: [0.29, 0.49]
    DocsPager: [0.28, 0.67]
    Home · playground-react: [0.28, 0.51]
    Home · playground-react: [0.28, 0.51]
    Home · playground-react: [0.26, 0.49]
    Home · playground-react: [0.25, 0.49]
    Home · playground-react: [0.25, 0.49]
    SelectItemIndicator: [0.25, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [App](playground-react-playgrounds-react-page-examples-combinations-form-app.md) | playground-react | React | 50.4 | Both can be read-only and appear elsewhere on the page, have a link that can go somewhere, and have text that can show content. | Only this one has a heading in text, a group and a link. Only App has a form that can submit a form, has a link that can open somewhere else, and has a link in a group. Not found in this one: what it is for. |
| [DocsPager](../rhodist-pilot-bits-ui/docs-docspager.md) | docs | Svelte | 61.6 | Both can appear only sometimes, have a link that can go somewhere, and have text that can show content. | Only this one can be read-only, appear elsewhere on the page and be hidden. Only DocsPager has text in a link. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md) | playground-react | React | 52.2 | Both can be read-only, appear elsewhere on the page and be hidden, and have text that can show content. | Only this one has a link that can go somewhere, and has a heading in text and an icon in a group. Only Home · playground-react has an icon in text and text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) | playground-react | React | 52.2 | Both can be read-only, appear elsewhere on the page and be hidden, and have text that can show content. | Only this one has a link that can go somewhere, and has a heading in text and an icon in a group. Only Home · playground-react has an icon in text and text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) | playground-react | React | 50.5 | Both can appear elsewhere on the page and be hidden, have a link that can go somewhere, and have text that can show content. | Only this one can be read-only, and has a heading in text and an icon in a group. Only Home · playground-react has a link that can be disabled, and has a button that can react to focus and show content. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md) | playground-react | React | 50.6 | Both can appear elsewhere on the page and appear only sometimes, and have a link that can go somewhere. | Only this one can be read-only and be hidden, and has text that can show content. Only Home · playground-react has a link that can be disabled, and has an icon in text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) | playground-react | React | 50.6 | Both can appear elsewhere on the page and appear only sometimes, and have a link that can go somewhere. | Only this one can be read-only and be hidden, and has text that can show content. Only Home · playground-react has a link that can be disabled, and has an icon in text. Not found in either: what it is for. |
| [SelectItemIndicator](../rhodist-pilot-primitives/radix-ui-react-select-selectitemindicator.md) | @radix-ui/react-select | React | 70.3 | Both can appear elsewhere on the page, be hidden and appear only sometimes, and have text that can show content. | Only this one can be read-only, has a link that can go somewhere, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in SelectItemIndicator: what it is for and what it is made of. |
