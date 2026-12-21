---
name: PropCopy
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/api-ref/prop-copy.svelte
framework: Svelte
written or installed: written
owner: none
score: 64.9
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - input documentation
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

# PropCopy

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PropCopy
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["PropCopy"]{1.0000, 1.0000, 0.7500, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Code"] --> c["PropCopy"]
  p1["Popover.Content"] --> c
  p2["Popover.Root"] --> c
  p3["Popover.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PropCopy
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PropCopy: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge · acme/react: [0.47, 0.28]
    Badge · docs: [0.47, 0.34]
    Badge · fixture/feature-react-wrapper: [0.47, 0.85]
    Blockquote · docs: [0.47, 0.34]
    Blockquote · naive-ui: [0.47, 0.64]
    Chip.Content: [0.47, 0.71]
    Chip.LeadingIcon: [0.47, 0.68]
    Chip.TrailingIcon: [0.47, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge · @acme/react](../rhodist-pilot-acme-design-system/acme-react-badge.md) | @acme/react | React | 51.8 | Both have text that can show content, and have room for content in text. | Only this one has a button. Not found in this one: what it is for. |
| [Badge · docs](docs-docs-src-lib-components-ui-badge-badge.md) | docs | Svelte | 55.4 | Both have text that can show content, and have room for content in text. | Only this one has a button. Not found in either: what it is for. |
| [Badge · @fixture/feature-react-wrapper](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badge.md) | @fixture/feature-react-wrapper | React | 85.8 | Both have text that can show content, and have room for content in text. | Only this one has a button. Not found in this one: what it is for. |
| [Blockquote · docs](docs-blockquote.md) | docs | Svelte | 55.4 | Both have text that can show content, and have room for content in text. | Only this one has a button. Not found in either: what it is for. |
| [Blockquote · naive-ui](../rhodist-pilot-naive-ui/naive-ui-blockquote.md) | naive-ui | Vue | 73.1 | Both have text that can show content, and have room for content in text. | Only this one has a button. Not found in either: what it is for. |
| [Chip.Content](../rhodist-pilot-spark-web/spark-ui-components-chip-content.md) | @spark-ui/components | React | 77.4 | Both have text that can show content, and have room for content in text. | Only this one has a button. Not found in this one: what it is for. |
| [Chip.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-leadingicon.md) | @spark-ui/components | React | 75.4 | Both have text that can show content, and have room for content in text. | Only this one has a button. Not found in this one: what it is for. |
| [Chip.TrailingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-trailingicon.md) | @spark-ui/components | React | 75.4 | Both have text that can show content, and have room for content in text. | Only this one has a button. Not found in this one: what it is for. |
