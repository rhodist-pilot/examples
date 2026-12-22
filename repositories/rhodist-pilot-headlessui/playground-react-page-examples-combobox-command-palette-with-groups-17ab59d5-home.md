---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/combobox/command-palette-with-groups.tsx
framework: React
written or installed: written
owner: none
score: 43.16
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - image name
  - keyboard operability
  - no known vulnerabilities
  - pluralization
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Home"]{0.3000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.4800, 0.5000, 0.3750, 0.8696}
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

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `command-palette-with-groups.tsx:32`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Combobox"] --> c["Home"]
  p1["Combobox.Input"] --> c
  p2["Combobox.Option"] --> c
  p3["Combobox.Options"] --> c
  p4["Fragment"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.48, 0.49]
    Home · playground-react: [0.35, 0.50]
    Home · playground-react: [0.35, 0.50]
    Home · playground-react: [0.35, 0.50]
    Home · playground-react: [0.32, 0.53]
    Home · playground-react: [0.31, 0.62]
    Home · playground-react: [0.28, 0.65]
    Home · playground-react: [0.28, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) | playground-react | React | 42.8 | Both can be read-only, appear elsewhere on the page and hold a value, and have an image that can show an image or media. | Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has an image that can show an image or media. Not found in either: what it is for. |
| [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has an image that can show an image or media. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has an image that can show an image or media. Not found in either: what it is for. |
| [Home · playground-react](playground-react-react-page-examples-combobox-combobox-virtualized-cded9e83-home.md) | playground-react | React | 44.7 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has an image that can show an image or media. Only Home · playground-react has an option in a combo box and a combo box in text. Not found in this one: what it is for. |
| [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) | playground-react | React | 50.6 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has an image that can show an image or media. Only Home · playground-react has a button that can show content and be pressed. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md) | playground-react | React | 52.2 | Both can be read-only, appear elsewhere on the page and be hidden, and have text that can show content. | Only this one can hold a value and change a value, and has an image that can show an image or media. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) | playground-react | React | 52.2 | Both can be read-only, appear elsewhere on the page and be hidden, and have text that can show content. | Only this one can hold a value and change a value, and has an image that can show an image or media. Not found in either: what it is for. |
