---
name: Breadcrumb.Separator
repository: rhodist-pilot/spark-web
source: packages/components/src/breadcrumb/BreadcrumbSeparator.tsx
framework: React
written or installed: written
owner: none
score: 82.22
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Breadcrumb.Separator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Breadcrumb.Separator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Breadcrumb.Separator"]{1.0000, 1.0000, 0.8889, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: asChild, className, ref, children. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ArrowVerticalRight"] --> c["Breadcrumb.Separator"]
  p1["Icon"] --> c
  c --> u0["A11yBreadcrumb"]
  c --> u1["ComponentDecisionGuide"]
```

**Components built on Breadcrumb.Separator**

- [A11yBreadcrumb](spark-a11ybreadcrumb.md)
- [ComponentDecisionGuide](spark-componentdecisionguide.md)

## Similarity

```mermaid
quadrantChart
    title Breadcrumb.Separator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Breadcrumb.Separator: [0.93, 0.50] radius: 8, color: #1a7f37
    A11ySkeleton: [0.52, 0.09]
    ProgressTracker.StepIndicator: [0.44, 0.41]
    ContextMenuDemoNested: [0.43, 0.11]
    DropdownMenuDemoNested: [0.43, 0.11]
    A11yRatingDisplay: [0.41, 0.17]
    A11yReport: [0.41, 0.03]
    Callout: [0.41, 0.17]
    Combobox.ItemIndicator: [0.41, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11ySkeleton](spark-a11yskeleton.md) | spark | React | 57.5 | Both can be hidden and appear only sometimes, and have text that can show content. | Only this one has an icon that can show content and draw a picture. Not found in this one: what it is for and what it is made of. |
| [ProgressTracker.StepIndicator](spark-ui-components-progresstracker-stepindicator.md) | @spark-ui/components | React | 76.9 | Both can be hidden and appear only sometimes, have text that can show content, and have an icon that can show content. | Only ProgressTracker.StepIndicator has text that can be hidden. Not found in either: what it is for and what it is made of. |
| [ContextMenuDemoNested](../rhodist-pilot-bits-ui/docs-contextmenudemonested.md) | docs | Svelte | 59.0 | Both can be hidden and appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon that can show content. Only ContextMenuDemoNested has an icon that can be hidden. Not found in this one: what it is for and what it is made of. Not found in ContextMenuDemoNested: what it is for. |
| [DropdownMenuDemoNested](../rhodist-pilot-bits-ui/docs-dropdownmenudemonested.md) | docs | Svelte | 59.0 | Both can be hidden and appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon that can show content. Only DropdownMenuDemoNested has an icon that can be hidden. Not found in this one: what it is for and what it is made of. Not found in DropdownMenuDemoNested: what it is for. |
| [A11yRatingDisplay](spark-a11yratingdisplay.md) | spark | React | 62.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content and draw a picture. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. |
| [A11yReport](spark-a11yreport.md) | spark | React | 52.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content and draw a picture. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in A11yReport: what it is for. |
| [Callout](spark-callout.md) | spark | React | 62.3 | Both can appear only sometimes, have text that can show content, and have an icon that can show content and draw a picture. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in Callout: what it is for. |
| [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md) | @spark-ui/components | React | 80.8 | Both can appear only sometimes, have text that can show content, and have an icon that can show content and draw a picture. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. |
