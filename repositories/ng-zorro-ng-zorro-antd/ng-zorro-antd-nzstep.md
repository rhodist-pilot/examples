---
component: NG-ZORRO/ng-zorro-antd#components/steps/step.component.ts:NzStep
name: NzStep
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 60.48
dimensions:
  accessibility: 0
  api-design: 0.725
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.4651
  resilience: 0.1875
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 20
failing:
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
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - translatable-text
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/form/form-label.component.ts:NzFormLabel
  - NG-ZORRO/ng-zorro-antd#components/card/card-meta.component.ts:NzCardMeta
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-content.component.ts:NzFloatButtonContent
  - NG-ZORRO/ng-zorro-antd#components/form/form-control.component.ts:NzFormControl
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b4039b95db31
---

# NzStep

[← all components](../../README.md) · 60.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzStep
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzStep"]{0.000, 1.000, 0.725, 0.000, 0.700, 0.465, 0.938, 1.000, 0.000, 0.188, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 73% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 2 of 5 | 47%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 19%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzTitle, nzSubtitle, nzDescription, nzDisabled, nzPercentage, nzSize, nzStatus, nzIcon. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 61345 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input defaults | API Design | 38% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 38% | Every optional input can be left out without breaking the component. | Add defensive access for the 5 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Compressed bundle size | Performance | 42% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 11097 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 63% | Every input declares its type. | Add types to every public input. Untyped: nzDisabled, nzStatus, nzIcon. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

19 elements, nested 5 deep: 0 interactive, 9 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-step
└─ div                   role="(dynamic)"
   ├─ div                when last is false
   ├─ div
   │  ├─ div             when showProgress is true
   │  │  └─ nz-progress
   │  ├─ span            when nzStatus is 'finish' and nzIcon is false
   │  │  └─ nz-icon
   │  ├─ span            when nzStatus is 'error'
   │  │  └─ nz-icon
   │  ├─ span            text from computed  ·  when nzIcon is false
   │  ├─ span            when nzIcon is true
   │  │  └─ nz-icon
   │  └─ span            when showProcessDot is true
   │     └─ span         conditionally
   └─ div
      ├─ div
      │  └─ div          when nzSubtitle is true
      └─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-step** — Rhodist could not tell what kind of element \<nz-step> is.
- (~) **nz-progress** — Rhodist could not tell what kind of element \<nz-progress> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzStep
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzStep: [0.93, 0.50] radius: 8, color: #1a7f37
    NzFormLabel: [0.82, 0.59]
    NzCardMeta: [0.54, 0.89]
    NzSpin: [0.49, 0.81]
    NzFloatButtonContent: [0.42, 0.83]
    NzFormControl: [0.35, 0.67]
    NzEmpty: [0.26, 0.75]
    NzCascaderOption: [0.10, 0.81]
    NzRibbon: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.29 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.29 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.30 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.30 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.31 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.31 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.32 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.32 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.32 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.32 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.33 | 1 | [App](ng-zorro-antd-app.md) |
| 0.33 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.33 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.33 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.34 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.34 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.34 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.34 | 1 | [Toc](../huntabyte-bits-ui/docs-toc.md) |
| 0.34 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.34 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.34 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.34 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.34 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.34 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.34 | 1 | [Callout](../leboncoin-spark-web/spark-callout.md) |
| 0.34 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.35 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.35 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.35 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.35 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.35 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.35 | 1 | [Statistic](../tusen-ai-naive-ui/naive-ui-statistic.md) |
| 0.35 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.35 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.35 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.35 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/steps/step.component.ts`
- Read on 2026-12-02
- Fingerprint `b4039b95db31`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
