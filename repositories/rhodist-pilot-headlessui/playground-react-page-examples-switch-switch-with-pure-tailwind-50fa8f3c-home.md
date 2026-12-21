---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/switch/switch-with-pure-tailwind.tsx
framework: React
written or installed: written
owner: none
score: 47.67
findings:
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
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
rhodist version: source-42e1f44fabbe
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{0.6923, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 0.3750, 1.0000}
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

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Switch"] --> c["Home"]
  p1["Switch.Group"] --> c
  p2["Switch.Label"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.59, 0.51]
    Home · playground-react: [0.25, 0.43]
    Home · playground-react: [0.25, 0.43]
    Home · playground-react: [0.25, 0.43]
    Home · playground-react: [0.23, 0.42]
    Home · playground-react: [0.23, 0.42]
    Checkbox: [0.22, 0.97]
    Combobox: [0.22, 0.88]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-tabs-tabs-with-pure-tailwind-home.md) | playground-react | React | 48.4 | Both can be read-only and appear elsewhere on the page, and have a button that can change a value and be on or off. | Only Home · playground-react has text that can show content. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has text that can show content, and has an icon in text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has text that can show content, and has an icon in text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has text that can show content, and has an icon in text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md) | playground-react | React | 43.2 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has an image that can show an image or media, and has text that can show content. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) | playground-react | React | 42.8 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has an image that can show an image or media, and has text that can show content. Not found in either: what it is for. |
| [Checkbox](headlessui-react-checkbox.md) | @headlessui/react | React | 78.5 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Only this one has a button that can change a value and be on or off, and has text. Not found in either: what it is for. |
| [Combobox](headlessui-react-combobox.md) | @headlessui/react | React | 70.3 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Only this one has a button that can change a value and be on or off, and has text. Not found in either: what it is for. |
