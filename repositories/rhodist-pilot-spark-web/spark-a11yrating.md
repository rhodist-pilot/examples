---
name: A11yRating
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Rating.tsx
framework: React
written or installed: written
owner: none
score: 62.52
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# A11yRating

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yRating
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yRating"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 10.4 KB of code from outside its repository, most of it from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Rating"] --> c["A11yRating"]
```

## Similarity

```mermaid
quadrantChart
    title A11yRating
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yRating: [0.93, 0.50] radius: 8, color: #1a7f37
    Rating: [0.66, 0.73]
    RatingStar: [0.38, 0.74]
    A11yInput: [0.29, 0.45]
    A11yDialog: [0.29, 0.45]
    A11yTextarea: [0.28, 0.50]
    RadioRoot: [0.28, 0.77]
    SegmentedControl.Item: [0.28, 0.80]
    ToastProvider: [0.27, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Rating](spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both have a radio group that can react to hover, be marked invalid and be required, and have a radio button that can react to hover. | This one is a region and Rating is a radio group. Only this one has a radio group in a region. |
| [RatingStar](spark-ui-components-ratingstar.md) | @spark-ui/components | React | 76.8 | Both have a radio button that can react to hover, carry a label, respond to keys and show content. | This one is a region and RatingStar is a radio button. Only this one has a radio group that can react to hover, be marked invalid and be required. Only RatingStar has room for content in a radio button. |
| [A11yInput](spark-a11yinput.md) | spark | React | 59.7 | Both are regions. Both can be marked invalid, be required, carry a description and work in a form. | Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only A11yInput has a text field that can be required, carry a description and be marked invalid. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both are regions. Both can be marked invalid, be required, carry a description and work in a form. | Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only A11yDialog has a text field that can be required and carry a description, and has text that can control another part. |
| [A11yTextarea](spark-a11ytextarea.md) | spark | React | 62.4 | Both are regions. Both can be marked invalid, be required, carry a description and work in a form. | Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only A11yTextarea has a text field that can be required, carry a description and be marked invalid. |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | @base-ui/react | React | 78.7 | Both have a radio button that can carry a label, respond to keys, show content and take focus. | This one is a region and RadioRoot is a radio button. Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only RadioRoot has a radio button that can be read-only, be required and react to focus. |
| [SegmentedControl.Item](spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both have a radio button that can show content, take focus, be pressed and change a value. | This one is a region and SegmentedControl.Item is a radio button. Only this one has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. Only SegmentedControl.Item has a radio button that can be disabled. |
| [ToastProvider](spark-ui-components-toastprovider.md) | @spark-ui/components | React | 78.6 | Both are regions. Both can carry a description, react to hover and respond to keys, and have text that can show content. | Only this one has a radio group that can be marked invalid and be required, and has a radio button that can change a value. Only ToastProvider has a region that can react to focus, react to hover and be pressed. |
