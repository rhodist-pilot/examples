---
component: NG-ZORRO/ng-zorro-antd#components/splitter/splitter-bar.component.ts:NzSplitterBar
name: NzSplitterBar
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@laffery"
ownerSource: codeowners
version: 22.2.1
score: 72.4
dimensions:
  accessibility: 0.7143
  api-design: 0.9143
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 0.625
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/divider/src/Divider.tsx:Divider
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/picker.component.ts:Picker
  - NG-ZORRO/ng-zorro-antd#components/rate/rate-item.component.ts:NzRateItem
  - tusen-ai/naive-ui#src/legacy-transfer/src/TransferList.tsx:TransferList
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: f58abd0ca95a
---

# NzSplitterBar

[← all components](../../README.md) · 72.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@laffery](https://github.com/laffery) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSplitterBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSplitterBar"]{0.714, 1.000, 0.914, 0.000, 0.538, 0.595, 0.917, 1.000, 0.625, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 7 | 71%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 91% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 63% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ariaNow, ariaMin, ariaMax, active, resizable, vertical, lazy, collapsible, constrainedOffset, onOffsetStart, onCollapse. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 59% | Raw bundle is 55983 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 2 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
[nz-splitter-bar]  role="separator"  ·  aria-valuenow="(dynamic)"  ·  aria-valuemin="(dynamic)"  ·  aria-valuemax="(dynamic)"
├─ div             when lazy is true
├─ div
├─ div             when collapsible.start is true
│  └─ nz-icon
└─ div             when collapsible.end is true
   └─ nz-icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSplitterBar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSplitterBar: [0.93, 0.50] radius: 8, color: #1a7f37
    Divider: [0.82, 0.36]
    NzCascaderOption: [0.80, 0.49]
    Picker: [0.39, 0.29]
    NzRateItem: [0.30, 0.38]
    TransferList · naive-ui: [0.12, 0.27]
    WaTab: [0.10, 0.80]
    WaDivider: [0.08, 0.90]
    Progress: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [Divider](../tusen-ai-naive-ui/naive-ui-divider.md) |
| 0.40 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.42 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.43 | 1 | [NzRateItem](ng-zorro-antd-nzrateitem.md) |
| 0.44 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.44 | 1 | [WaTab](../shoelace-style-webawesome/awesome-me-webawesome-watab.md) |
| 0.44 | 1 | [WaDivider](../shoelace-style-webawesome/awesome-me-webawesome-wadivider.md) |
| 0.44 | 1 | [Progress](../tusen-ai-naive-ui/naive-ui-progress.md) |
| 0.44 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.44 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-src-avatar-group-src-avatargroup-avatargroup.md) |
| 0.44 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.44 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.44 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.44 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.44 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.44 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.44 | 1 | [Banner](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.44 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.44 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.44 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.45 | 1 | [NMenuOption](../tusen-ai-naive-ui/naive-ui-nmenuoption.md) |
| 0.45 | 1 | [MenuSeparator](../radix-ui-primitives/radix-ui-react-menu-menuseparator.md) |
| 0.45 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.45 | 1 | [WaProgressBar](../shoelace-style-webawesome/awesome-me-webawesome-waprogressbar.md) |
| 0.45 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.45 | 1 | [ColorInput](../ant-design-ant-design/antd-colorinput.md) |
| 0.45 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.45 | 1 | [NzTabBody](ng-zorro-antd-nztabbody.md) |
| 0.45 | 1 | [NzSliderTrack](ng-zorro-antd-nzslidertrack.md) |
| 0.45 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.45 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.45 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.45 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.45 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.45 | 1 | [BackTop](../ant-design-ant-design/antd-components-back-top-index-backtop.md) |
| 0.45 | 1 | [Close](../tusen-ai-naive-ui/naive-ui-close.md) |
| 0.45 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |
| 0.45 | 1 | [Hr](../tusen-ai-naive-ui/naive-ui-hr.md) |
| 0.45 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlist-transferlist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/splitter/splitter-bar.component.ts`
- Read on 2026-12-02
- Fingerprint `f58abd0ca95a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
