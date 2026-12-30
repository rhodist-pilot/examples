---
name: Skeleton
repository: rhodist-pilot/ant-design
source: components/skeleton/Skeleton.tsx
framework: React
written or installed: written
owner: none
score: 85.86
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Skeleton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Skeleton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Skeleton"]{1.0000, 0.8500, 0.6779, 0.8800, 0.5000, 1.0000, 1.0000, 0.3846, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 84.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 307.9 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, rootClassName, style, classNames, styles, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Element"] --> c["Skeleton"]
  p1["Paragraph"] --> c
  p2["Title"] --> c
  c --> u0["Card"]
  c --> u1["DrawerPanel"]
  c --> u2["Modal"]
  c --> u3["Statistic"]
```

**Components built on Skeleton**

- [Card](antd-card.md)
- [DrawerPanel](antd-drawerpanel.md)
- [Modal](antd-modal.md)
- [Statistic](antd-statistic.md)

## Similarity

```mermaid
quadrantChart
    title Skeleton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Skeleton: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfirmDialogWrapper: [0.38, 0.25]
    Drawer: [0.38, 0.43]
    DrawerPanel: [0.38, 0.28]
    HookModal: [0.38, 0.11]
    Modal: [0.38, 0.34]
    NzSkeleton: [0.38, 0.19]
    Paragraph: [0.33, 0.26]
    LinkPreviewDemoTransition: [0.32, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConfirmDialogWrapper](antd-confirmdialogwrapper.md) | antd | React | 70.9 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only ConfirmDialogWrapper can show content, and has room for content. Not found in either: what it is for. |
| [Drawer](antd-drawer.md) | antd | React | 81.7 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only Drawer can show content, and has room for content. Not found in either: what it is for. |
| [DrawerPanel](antd-drawerpanel.md) | antd | React | 72.8 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only DrawerPanel can show content, and has room for content. Not found in either: what it is for. |
| [HookModal](antd-hookmodal.md) | antd | React | 62.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only HookModal can show content, and has room for content. Not found in either: what it is for. |
| [Modal](antd-modal.md) | antd | React | 76.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only Modal can show content, and has room for content. Not found in either: what it is for. |
| [NzSkeleton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzskeleton.md) | ng-zorro-antd | Angular | 67.4 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only NzSkeleton can show content, and has room for content. Not found in either: what it is for. |
| [Paragraph](antd-paragraph.md) | antd | React | 71.7 | Both can appear only sometimes, and have a list item in a list and a list. | Only this one has a heading and text. Not found in this one: what it is for. |
| [LinkPreviewDemoTransition](../rhodist-pilot-bits-ui/docs-linkpreviewdemotransition.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have a heading and text. | Only this one has a list item in a list and a list. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
