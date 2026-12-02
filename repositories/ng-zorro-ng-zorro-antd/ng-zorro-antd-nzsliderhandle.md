---
component: NG-ZORRO/ng-zorro-antd#components/slider/handle.component.ts:NzSliderHandle
name: NzSliderHandle
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 68.77
dimensions:
  accessibility: null
  api-design: 0.85
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.4642
  resilience: 0.15
  security: 1
  testing: 0.48
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/drawer/Drawer.tsx:Drawer
  - ant-design/ant-design#components/grid/row.tsx:Row
  - tusen-ai/naive-ui#src/legacy-transfer/src/TransferListItem.tsx:TransferListItem
  - tusen-ai/naive-ui#src/transfer/src/TransferListItem.tsx:TransferListItem
  - NG-ZORRO/ng-zorro-antd#components/form/form-control.component.ts:NzFormControl
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0514aa469ded
---

# NzSliderHandle

[← all components](../../README.md) · 68.8 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSliderHandle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzSliderHandle"]{1.000, 0.850, 0.000, 0.480, 0.464, 0.938, 1.000, 0.150, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 85% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 48%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 46%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 15%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: vertical, reverse, offset, value, tooltipVisible, tooltipPlacement, tooltipFormatter, active, dir, dragging. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 69964 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 30% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 30% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Compressed bundle size | Performance | 41% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 11125 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-slider-handle
└─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-slider-handle** — Rhodist could not tell what kind of element \<nz-slider-handle> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSliderHandle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSliderHandle: [0.93, 0.50] radius: 8, color: #1a7f37
    Drawer: [0.82, 0.81]
    Row: [0.57, 0.90]
    TransferListItem · naive-ui: [0.43, 0.49]
    TransferListItem · naive-ui: [0.42, 0.36]
    NzFormControl: [0.17, 0.45]
    Badge: [0.11, 0.35]
    NotificationProvider: [0.10, 0.29]
    TransferList · naive-ui: [0.08, 0.29]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [Drawer](../ant-design-ant-design/antd-drawer.md) |
| 0.27 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.27 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.27 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.28 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.28 | 1 | [Badge](../tusen-ai-naive-ui/naive-ui-badge.md) |
| 0.28 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.28 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.28 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.29 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.29 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.29 | 1 | [NzTreeDropIndicator](ng-zorro-antd-nztreedropindicator.md) |
| 0.29 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.29 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.29 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.29 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.29 | 1 | [SliderTooltip](../ant-design-ant-design/antd-slidertooltip.md) |
| 0.29 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.29 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.30 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.30 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.30 | 1 | [NzSubmenuInlineChild](ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.30 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.30 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.30 | 1 | [Body](../tusen-ai-naive-ui/naive-ui-body.md) |
| 0.30 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.30 | 1 | [PanelHeader](../tusen-ai-naive-ui/naive-ui-panelheader.md) |
| 0.30 | 1 | [NzTabBody](ng-zorro-antd-nztabbody.md) |
| 0.30 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.30 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlist-transferlist.md) |
| 0.30 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.30 | 2 | [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md), [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) |
| 0.30 | 1 | [ColorInputUnit](../tusen-ai-naive-ui/naive-ui-colorinputunit.md) |
| 0.31 | 1 | [NoCompactStyle](../ant-design-ant-design/antd-nocompactstyle.md) |
| 0.31 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.31 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.31 | 1 | [NzSliderTrack](ng-zorro-antd-nzslidertrack.md) |
| 0.31 | 1 | [QrCode](../tusen-ai-naive-ui/naive-ui-qrcode.md) |
| 0.31 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/slider/handle.component.ts`
- Read on 2026-12-02
- Fingerprint `0514aa469ded`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
