---
component: NG-ZORRO/ng-zorro-antd#components/color-picker/color-format.component.ts:NzColorFormat
name: NzColorFormat
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 68.87
dimensions:
  accessibility: 0.5625
  api-design: 1
  code-quality: 0.9375
  composition: 0.6
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.2949
  resilience: 0.5
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - form-field-name
  - form-integration
  - import-hygiene
  - input-documentation
  - labels-from-page
  - loading-state-handling
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/picker.component.ts:Picker
  - NG-ZORRO/ng-zorro-antd#components/tree-view/checkbox.ts:NzTreeNodeCheckbox
  - codesandbox/sandpack#dist/index.mjs:SandpackConsole
  - codesandbox/sandpack#dist/unstyled/index.mjs:SandpackConsole
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/app.component.ts:App
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3cbfb0e8621c
---

# NzColorFormat

[← all components](../../README.md) · 68.9 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzColorFormat
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzColorFormat"]{0.563, 1.000, 1.000, 0.000, 0.600, 0.295, 0.938, 1.000, 0.500, 0.600, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 56%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 2 of 5 | 29%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: format, colorValue, clearColor, nzDisabledAlpha, onFormatChange, onNzOnFormatChange. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 325199 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 48478 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

26 elements, nested 5 deep: 1 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-color-format
├─ div
│  └─ nz-select
│     ├─ nz-option
│     ├─ nz-option
│     └─ nz-option
├─ div
│  ├─ div                    when validateForm.controls.isFormat.value is 'hex'
│  │  └─ nz-input-wrapper
│  │     └─ input
│  ├─ div                    when validateForm.controls.isFormat.value is not 'hex' and validateForm.controls.isFormat.value is 'hsb'
│  │  ├─ div
│  │  │  └─ nz-input-number
│  │  ├─ div
│  │  │  └─ nz-input-number
│  │  └─ div
│  │     └─ nz-input-number
│  └─ div                    when validateForm.controls.isFormat.value is not 'hex' and validateForm.controls.isFormat.value is not 'hsb'
│     ├─ div
│     │  └─ nz-input-number
│     ├─ div
│     │  └─ nz-input-number
│     └─ div
│        └─ nz-input-number
└─ div                       when nzDisabledAlpha is false
   └─ nz-input-number
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-color-format** — Rhodist could not tell what kind of element \<nz-color-format> is.
- (~) **nz-select** — Rhodist could not tell what kind of element \<nz-select> is.
- (~) **nz-option** — Rhodist could not tell what kind of element \<nz-option> is.
- (~) **nz-option** — Rhodist could not tell what kind of element \<nz-option> is.
- (~) **nz-option** — Rhodist could not tell what kind of element \<nz-option> is.
- (~) **nz-input-wrapper** — Rhodist could not tell what kind of element \<nz-input-wrapper> is.
- (!) **input** — Interactive, with no accessible name.
- (~) **nz-input-number** — Rhodist could not tell what kind of element \<nz-input-number> is.
- (~) **nz-input-number** — Rhodist could not tell what kind of element \<nz-input-number> is.
- (~) **nz-input-number** — Rhodist could not tell what kind of element \<nz-input-number> is.
- (~) **nz-input-number** — Rhodist could not tell what kind of element \<nz-input-number> is.
- (~) **nz-input-number** — Rhodist could not tell what kind of element \<nz-input-number> is.
- (~) **nz-input-number** — Rhodist could not tell what kind of element \<nz-input-number> is.
- (~) **nz-input-number** — Rhodist could not tell what kind of element \<nz-input-number> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzColorFormat
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzColorFormat: [0.93, 0.50] radius: 8, color: #1a7f37
    Picker: [0.82, 0.48]
    NzTreeNodeCheckbox: [0.41, 0.65]
    SandpackConsole · codesandbox/sandpack-react +1 tied: [0.21, 0.10]
    App: [0.19, 0.24]
    Searchbar: [0.18, 0.46]
    NzColorBlock: [0.17, 0.60]
    NzCascaderOption: [0.13, 0.60]
    NzSider: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.37 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.38 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.38 | 1 | [App](ng-zorro-antd-app.md) |
| 0.38 | 1 | [Searchbar](ng-zorro-antd-searchbar.md) |
| 0.38 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.39 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.39 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.39 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.39 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.40 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.40 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.40 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.40 | 1 | [NzEmptyDefault](ng-zorro-antd-nzemptydefault.md) |
| 0.40 | 1 | [NzGraphMinimap](ng-zorro-antd-nzgraphminimap.md) |
| 0.40 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.40 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.40 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.40 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.40 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.40 | 1 | [ResizableTableContainer](../leboncoin-spark-web/spark-ui-components-resizabletablecontainer.md) |
| 0.40 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.40 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.40 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.40 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.40 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.41 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.41 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.41 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.41 | 1 | [NDialogEnvironment](../tusen-ai-naive-ui/naive-ui-ndialogenvironment.md) |
| 0.41 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.41 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.41 | 1 | [Body](../tusen-ai-naive-ui/naive-ui-body.md) |
| 0.41 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.41 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.41 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.41 | 1 | [ColorPickerPanel](../ant-design-ant-design/antd-colorpickerpanel.md) |
| 0.41 | 1 | [CdkVirtualScrollViewport](../angular-components/angular-cdk-cdkvirtualscrollviewport.md) |
| 0.41 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/color-picker/color-format.component.ts`
- Read on 2026-12-02
- Fingerprint `3cbfb0e8621c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
