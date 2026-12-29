---
name: HookModal
repository: rhodist-pilot/ant-design
source: components/modal/useModal/HookModal.tsx
framework: React
written or installed: written
owner: none
score: 62.48
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# HookModal

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title HookModal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["HookModal"]{1.0000, 0.7500, 0.2857, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: afterClose, config, onConfirm. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 212.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 30.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 484.0 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: afterClose (event). Rename them to match. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ConfirmDialog"] --> c["HookModal"]
```

## Similarity

```mermaid
quadrantChart
    title HookModal
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    HookModal: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfirmDialogWrapper: [0.42, 0.64]
    Drawer: [0.42, 0.82]
    DrawerPanel: [0.42, 0.65]
    Modal: [0.42, 0.73]
    NzSkeleton: [0.42, 0.58]
    Skeleton: [0.38, 0.89]
    AccordionMountAnimationTest: [0.32, 0.66]
    AccordionMultiTest: [0.32, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfirmDialogWrapper](antd-confirmdialogwrapper.md) | antd | React | 70.9 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [Drawer](antd-drawer.md) | antd | React | 81.7 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [DrawerPanel](antd-drawerpanel.md) | antd | React | 71.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [Modal](antd-modal.md) | antd | React | 76.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [NzSkeleton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzskeleton.md) | ng-zorro-antd | Angular | 67.4 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [Skeleton](antd-skeleton.md) | antd | React | 85.9 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only this one can show content, and has room for content. Not found in either: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMultiTest: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
