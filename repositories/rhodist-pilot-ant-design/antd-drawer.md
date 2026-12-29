---
name: Drawer
repository: rhodist-pilot/ant-design
source: components/drawer/Drawer.tsx
framework: React
written or installed: written
owner: none
score: 81.71
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Drawer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Drawer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Drawer"]{1.0000, 1.0000, 0.5598, 0.7639, 0.9077, 0.5000, 0.8736, 1.0000, 0.1389, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 31 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 120.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 454.6 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 18.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 36 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: afterOpenChange (event), title (slot), footer (slot), extra (slot), closeIcon (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: closeIcon, children, rootClassName, defaultSize, prefixCls, panelRef, aria-labelledby. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 305 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ContextIsolator"] --> c["Drawer"]
  p1["DrawerPanel"] --> c
  p2["RcDrawer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Drawer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Drawer: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfirmDialogWrapper: [0.42, 0.32]
    DrawerPanel: [0.42, 0.33]
    HookModal: [0.42, 0.18]
    Modal: [0.42, 0.41]
    NzSkeleton: [0.42, 0.26]
    Skeleton: [0.38, 0.57]
    AccordionMountAnimationTest: [0.32, 0.34]
    AccordionMultiTest: [0.32, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfirmDialogWrapper](antd-confirmdialogwrapper.md) | antd | React | 70.9 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [DrawerPanel](antd-drawerpanel.md) | antd | React | 71.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [HookModal](antd-hookmodal.md) | antd | React | 62.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [Modal](antd-modal.md) | antd | React | 76.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [NzSkeleton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzskeleton.md) | ng-zorro-antd | Angular | 67.4 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [Skeleton](antd-skeleton.md) | antd | React | 85.9 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only this one can show content, and has room for content. Not found in either: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMultiTest: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
