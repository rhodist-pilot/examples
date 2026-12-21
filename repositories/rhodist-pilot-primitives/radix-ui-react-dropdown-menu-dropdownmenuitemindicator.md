---
name: DropdownMenuItemIndicator
repository: rhodist-pilot/primitives
source: packages/react/dropdown-menu/src/dropdown-menu.tsx
framework: React
written or installed: written
owner: none
score: 71.89
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DropdownMenuItemIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuItemIndicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DropdownMenuItemIndicator"]{1.0000, 0.8000, 0.0714, 0.7000, 0.7143, 0.9467, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeDropdownMenu. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **File size.** The component is 402 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `dropdown-menu.tsx:207`: Using a spread operator here creates a new object unnecessarily.
  - `dropdown-menu.tsx:463`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["MenuPrimitive.ItemIndicator"] --> c["DropdownMenuItemIndicator"]
```

## Similarity

```mermaid
quadrantChart
    title DropdownMenuItemIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenuItemIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Description: [0.51, 0.52]
    AlertDialogDescription: [0.51, 0.52]
    Avatar: [0.51, 0.49]
    AvatarFallback: [0.51, 0.79]
    AvatarRoot: [0.51, 0.64]
    BadgeUIView: [0.51, 0.61]
    BitsConfigTest: [0.51, 0.45]
    CardContent: [0.51, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [Avatar](radix-ui-react-avatar-avatar.md) | @radix-ui/react-avatar | React | 71.5 | Both have text that can show content. | Not found in either: what it is for. |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 89.2 | Both have text that can show content. | Not found in this one: what it is for. |
| [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md) | @base-ui/react | React | 80.3 | Both have text that can show content. | Not found in either: what it is for. |
| [BadgeUIView](../rhodist-pilot-spark-ios/spark-badgeuiview.md) | Spark | UIKit | 78.2 | Both have text that can show content. | Not found in either: what it is for. |
| [BitsConfigTest](../rhodist-pilot-bits-ui/tests-bitsconfigtest.md) | tests | Svelte | 69.0 | Both have text that can show content. | Not found in either: what it is for. |
| [CardContent](../rhodist-pilot-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md) | spark-catalog | Jetpack Compose | 63.3 | Both have text that can show content. | Not found in either: what it is for. |
