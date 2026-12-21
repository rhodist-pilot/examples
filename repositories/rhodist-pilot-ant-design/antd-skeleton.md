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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 84709 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 13811 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 307.9 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: active, loading, prefixCls, className, rootClassName, style, avatar, title, paragraph, round, classNames, styles, children. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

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
    DrawerPanel: [0.38, 0.26]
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
| [DrawerPanel](antd-drawerpanel.md) | antd | React | 71.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only DrawerPanel can show content, and has room for content. Not found in either: what it is for. |
| [HookModal](antd-hookmodal.md) | antd | React | 62.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only HookModal can show content, and has room for content. Not found in either: what it is for. |
| [Modal](antd-modal.md) | antd | React | 76.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only Modal can show content, and has room for content. Not found in either: what it is for. |
| [NzSkeleton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzskeleton.md) | ng-zorro-antd | Angular | 67.4 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only NzSkeleton can show content, and has room for content. Not found in either: what it is for. |
| [Paragraph](antd-paragraph.md) | antd | React | 71.7 | Both can appear only sometimes, and have a list item in a list and a list. | Only this one has a heading and text. Not found in this one: what it is for. |
| [LinkPreviewDemoTransition](../rhodist-pilot-bits-ui/docs-linkpreviewdemotransition.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have a heading and text. | Only this one has a list item in a list and a list. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
