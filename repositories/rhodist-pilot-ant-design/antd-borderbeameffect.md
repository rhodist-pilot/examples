---
name: BorderBeamEffect
repository: rhodist-pilot/ant-design
source: components/border-beam/BorderBeamEffect.tsx
framework: React
written or installed: written
owner: none
score: 74.51
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# BorderBeamEffect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BorderBeamEffect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BorderBeamEffect"]{1.0000, 1.0000, 0.6000, 0.2143, 0.7000, 0.5000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, hostDom, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 28.3 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["BorderBeamEffectElement"] --> c["BorderBeamEffect"]
  c --> u0["BorderBeam"]
```

**Components built on BorderBeamEffect**

- [BorderBeam](antd-borderbeam.md)

## Similarity

```mermaid
quadrantChart
    title BorderBeamEffect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BorderBeamEffect: [0.93, 0.50] radius: 8, color: #1a7f37
    BorderBeam: [0.61, 0.50]
    NavigationMenuIndicator: [0.61, 0.49]
    DialogBackdrop: [0.51, 0.63]
    SelectSeparator: [0.51, 0.44]
    AlertDialogPortal: [0.39, 0.44]
    Announce: [0.39, 0.56]
    ComboboxOptions: [0.39, 0.51]
    ContextMenuPortal: [0.39, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BorderBeam](antd-borderbeam.md) | antd | React | 74.8 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [NavigationMenuIndicator](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuindicator.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DialogBackdrop](../rhodist-pilot-headlessui/headlessui-vue-dialogbackdrop.md) | @headlessui/vue | Vue | 82.5 | Both can appear elsewhere on the page, be hidden and show content. | Only this one can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [SelectSeparator](../rhodist-pilot-primitives/radix-ui-react-select-selectseparator.md) | @radix-ui/react-select | React | 71.1 | Both can appear elsewhere on the page, be hidden and show content. | Only this one can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can be hidden. Not found in either: what it is for and what it is made of. |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in Announce: what it is for. |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-react-comboboxoptions.md) | @headlessui/react | React | 75.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in ComboboxOptions: what it is for. |
| [ContextMenuPortal](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuportal.md) | @radix-ui/react-context-menu | React | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in ContextMenuPortal: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
