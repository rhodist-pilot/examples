---
name: ToggleGroup.Toggle
repository: rhodist-pilot/spark-web
source: packages/components/src/toggle-group/ToggleGroupToggle.tsx
framework: React
written or installed: written
owner: none
score: 82.05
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
very similar components:
  - Toggle · @base-ui/react
  - Toggle · @radix-ui/react-toggle
  - VueSwitch
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ToggleGroup.Toggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToggleGroup.Toggle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ToggleGroup.Toggle"]{1.0000, 0.9286, 0.6875, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Toggle"] --> c["ToggleGroup.Toggle"]
```

## Similarity

```mermaid
quadrantChart
    title ToggleGroup.Toggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToggleGroup.Toggle: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle · base-ui/react: [0.85, 0.51]
    Toggle · radix-ui/react-toggle: [0.82, 0.58]
    VueSwitch: [0.78, 0.45]
    Toggle · bits-ui: [0.67, 0.34]
    ToastAction: [0.54, 0.56]
    AlertDialog.Action: [0.51, 0.47]
    AlertDialog.Cancel: [0.51, 0.47]
    AlertDialogAction: [0.51, 0.35]
```

The most similar is Toggle · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toggle · @base-ui/react](../mui-base-ui/base-ui-react-toggle.md) | @base-ui/react | React | 82.7 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | — |
| [Toggle · @radix-ui/react-toggle](../rhodist-pilot-primitives/radix-ui-react-toggle-toggle.md) | @radix-ui/react-toggle | React | 86.8 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one can appear only sometimes. |
| [VueSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-vueswitch.md) | @fixture/feature-stated-role | Vue | 79.2 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one can appear only sometimes. Only VueSwitch has room for content in a button. |
| [Toggle · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toggle.md) | bits-ui | Svelte | 72.7 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only Toggle · bits-ui has a button that can be disabled, and has room for content in a button and room for content. |
| [ToastAction](../mui-base-ui/base-ui-react-toastaction.md) | @base-ui/react | React | 85.5 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can stay pressed. |
| [AlertDialog.Action](spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can stay pressed. |
| [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can stay pressed. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can stay pressed. |
