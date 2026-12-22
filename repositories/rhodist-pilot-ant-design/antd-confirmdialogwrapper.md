---
name: ConfirmDialogWrapper
repository: rhodist-pilot/ant-design
source: components/modal/ConfirmDialog.tsx
framework: React
written or installed: written
owner: none
score: 70.9
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ConfirmDialogWrapper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfirmDialogWrapper
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ConfirmDialogWrapper"]{1.0000, 0.4063, 0.2381, 0.8769, 0.5000, 0.8042, 1.0000, 0.1064, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 42 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, afterClose, close, autoFocusButton, rootPrefixCls, iconPrefixCls, locale, className, rootClassName, open, title, content, onOk, onCancel, okButtonProps, cancelButtonProps, centered, width, okText, okType, cancelText, icon, maskClosable, mask, zIndex, okCancel, style, wrapClassName, maskStyle, type, keyboard, getContainer, transitionName, maskTransitionName, direction, bodyStyle, closeIcon, footer, modalRender, focusTriggerAfterClose, focusable, closable, classNames, styles. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 48 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: afterClose (event), close (event), title (slot), content (slot), okText (slot), cancelText (slot), icon (slot), closeIcon (slot), modalRender (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 211164 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 30549 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 484.0 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ConfigProvider"] --> c["ConfirmDialogWrapper"]
  p1["ConfirmDialog"] --> c
  p2["Modal"] --> c
  c --> u0["HookModal"]
```

**Components built on ConfirmDialogWrapper**

- [HookModal](antd-hookmodal.md)

## Similarity

```mermaid
quadrantChart
    title ConfirmDialogWrapper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfirmDialogWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    Drawer: [0.42, 0.68]
    DrawerPanel: [0.42, 0.51]
    HookModal: [0.42, 0.36]
    Modal: [0.42, 0.59]
    NzSkeleton: [0.42, 0.44]
    Skeleton: [0.38, 0.75]
    AccordionMountAnimationTest: [0.32, 0.52]
    AccordionMultiTest: [0.32, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Drawer](antd-drawer.md) | antd | React | 81.7 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [DrawerPanel](antd-drawerpanel.md) | antd | React | 71.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [HookModal](antd-hookmodal.md) | antd | React | 62.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [Modal](antd-modal.md) | antd | React | 76.5 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [NzSkeleton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzskeleton.md) | ng-zorro-antd | Angular | 67.4 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Not found in either: what it is for. |
| [Skeleton](antd-skeleton.md) | antd | React | 85.9 | Both can appear only sometimes, and have a list item in a list, a heading and a list. | Only this one can show content, and has room for content. Not found in either: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMultiTest: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
