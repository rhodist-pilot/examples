---
component: NG-ZORRO/ng-zorro-antd#components/layout/sider.component.ts:NzSider
name: NzSider
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 66.31
dimensions:
  accessibility: 0.3333
  api-design: 0.8667
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5062
  resilience: 0.5
  security: 1
  testing: 0.5385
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
  - input-documentation
  - keyboard-operability
  - loading-state-handling
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/steps/steps.component.ts:NzSteps
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-top.component.ts:NzFloatButtonTop
  - NG-ZORRO/ng-zorro-antd#components/form/form-control.component.ts:NzFormControl
  - NG-ZORRO/ng-zorro-antd#components/select/select-item.component.ts:NzSelectItem
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-group.component.ts:NzFloatButtonGroup
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f71b12838bc7
---

# NzSider

[← all components](../../README.md) · 66.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSider"]{0.333, 1.000, 0.867, 0.000, 0.538, 0.506, 0.938, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 87% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 51%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onNzCollapsedChange, nzWidth, nzTheme, nzCollapsedWidth, nzBreakpoint, nzZeroTrigger, nzTrigger, nzReverseArrow, nzCollapsible, nzCollapsed. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 126951 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Compressed bundle size | Performance | 57% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 19076 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Typed inputs | API Design | 60% | Every input declares its type. | Add types to every public input. Untyped: nzCollapsedWidth, nzReverseArrow, nzCollapsible, nzCollapsed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-sider
├─ div
│  └─ ng-content  slot: default
└─ div            when nzCollapsible is true and nzTrigger is provided
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-sider** — Rhodist could not tell what kind of element \<nz-sider> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSider: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSteps: [0.82, 0.90]
    NzFloatButtonTop: [0.32, 0.49]
    NzFormControl: [0.24, 0.54]
    NzSelectItem: [0.21, 0.60]
    NzFloatButtonGroup: [0.20, 0.76]
    NzCardMeta: [0.13, 0.89]
    NzRadioGroup: [0.11, 0.74]
    NzCascaderOption: [0.08, 0.77]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.31 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.31 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.32 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.32 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.32 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.32 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.33 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.33 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.33 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.33 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.34 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.34 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.34 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.34 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.34 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.34 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.34 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.34 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.34 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.34 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.35 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.35 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.35 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.35 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.35 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.35 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.35 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.35 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.35 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.35 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.36 | 1 | [NzSplitterPanel](ng-zorro-antd-nzsplitterpanel.md) |
| 0.36 | 1 | [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) |
| 0.36 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.36 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.36 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.36 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.36 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.36 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/layout/sider.component.ts`
- Read on 2026-12-02
- Fingerprint `f71b12838bc7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
