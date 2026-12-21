---
name: Page
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/rsc/page.tsx
framework: React
written or installed: written
owner: none
score: 54.5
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
rhodist version: source-42e1f44fabbe
---

# Page

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Page"]{1.0000, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.2857, 0.3750, 1.0000}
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

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 5 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["AspectRatio.Root"] --> c["Page"]
  p1["Label.Root"] --> c
  p2["Separator.Root"] --> c
  p3["VisuallyHidden.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    NzHighlight: [0.52, 0.64]
    AlertDialog.Description: [0.46, 0.81]
    AlertDialogDescription: [0.46, 0.81]
    Avatar: [0.46, 0.78]
    AvatarFallback: [0.46, 0.97]
    AvatarRoot: [0.46, 0.93]
    BadgeUIView: [0.46, 0.90]
    BitsConfigTest: [0.46, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzHighlight](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) | ng-zorro-antd | Angular | 62.9 | Both have text that can show content. | Not found in this one: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [Avatar](radix-ui-react-avatar-avatar.md) | @radix-ui/react-avatar | React | 71.5 | Both have text that can show content. | Not found in either: what it is for. |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 89.2 | Both have text that can show content. | Not found in this one: what it is for. |
| [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md) | @base-ui/react | React | 80.3 | Both have text that can show content. | Not found in either: what it is for. |
| [BadgeUIView](../rhodist-pilot-spark-ios/spark-badgeuiview.md) | Spark | UIKit | 78.2 | Both have text that can show content. | Not found in either: what it is for. |
| [BitsConfigTest](../rhodist-pilot-bits-ui/tests-bitsconfigtest.md) | tests | Svelte | 69.0 | Both have text that can show content. | Not found in either: what it is for. |
