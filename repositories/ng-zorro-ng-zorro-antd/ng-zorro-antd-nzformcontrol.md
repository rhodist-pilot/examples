---
component: NG-ZORRO/ng-zorro-antd#components/form/form-control.component.ts:NzFormControl
name: NzFormControl
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@danranVm"
ownerSource: codeowners
version: 22.2.1
score: 67.47
dimensions:
  accessibility: 0.6667
  api-design: 0.8519
  code-quality: 0.9188
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.3298
  resilience: 0.0556
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/form/form-label.component.ts:NzFormLabel
  - ant-design/ant-design#components/grid/row.tsx:Row
  - NG-ZORRO/ng-zorro-antd#components/menu/menu-group.component.ts:NzMenuGroup
  - NG-ZORRO/ng-zorro-antd#components/card/card-meta.component.ts:NzCardMeta
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-panel/tab-panel.ts:WaTabPanel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a09c014f92a6
---

# NzFormControl

[← all components](../../README.md) · 67.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@danranVm](https://github.com/danranVm) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzFormControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzFormControl"]{0.667, 1.000, 0.852, 0.000, 0.440, 0.330, 0.919, 1.000, 0.056, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 85% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 6%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzSuccessTip, nzWarningTip, nzErrorTip, nzValidatingTip, nzExtra, nzAutoTips, nzDisableAutoTips, nzHasFeedback, nzValidateStatus. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 123791 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 19839 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 11% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 11% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-form-control
├─ div
│  └─ div
│     └─ ng-content  slot: default
├─ div               when innerTip is true
│  └─ div            role="alert"
└─ div               when nzExtra is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-form-control** — Rhodist could not tell what kind of element \<nz-form-control> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzFormControl
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzFormControl: [0.93, 0.50] radius: 8, color: #1a7f37
    NzFormLabel: [0.82, 0.41]
    Row: [0.65, 0.79]
    NzMenuGroup: [0.54, 0.57]
    NzCardMeta: [0.45, 0.75]
    WaTabPanel: [0.40, 0.90]
    Typography.Text: [0.26, 0.69]
    NzFloatButtonContent: [0.14, 0.69]
    NzListItemExtra: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.23 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.24 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.25 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.25 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.26 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.27 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.27 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.27 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.28 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.28 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.28 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.28 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.28 | 1 | [FloatingProvider](../tailwindlabs-headlessui/headlessui-react-floatingprovider.md) |
| 0.28 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.28 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.29 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.29 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.29 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.29 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.29 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.29 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.29 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.29 | 1 | [NzSplitterPanel](ng-zorro-antd-nzsplitterpanel.md) |
| 0.30 | 3 | [Combobox.Portal](../leboncoin-spark-web/spark-ui-components-combobox-portal.md), [Dropdown.Portal](../leboncoin-spark-web/spark-ui-components-dropdown-portal.md), [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) |
| 0.30 | 1 | [NzTimelineItem](ng-zorro-antd-nztimelineitem.md) |
| 0.30 | 1 | [PopoverOverlay](../tailwindlabs-headlessui/headlessui-vue-popoveroverlay.md) |
| 0.30 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.30 | 1 | [Drawer](../ant-design-ant-design/antd-drawer.md) |
| 0.30 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.30 | 7 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md), [NzFormSplit](ng-zorro-antd-nzformsplit.md) and 1 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/form/form-control.component.ts`
- Read on 2026-12-02
- Fingerprint `a09c014f92a6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
