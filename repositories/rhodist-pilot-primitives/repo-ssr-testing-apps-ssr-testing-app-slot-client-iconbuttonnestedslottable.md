---
component: rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:IconButtonNestedSlottable
name: IconButtonNestedSlottable
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 42.44
dimensions:
  accessibility: 0.5
  api-design: 0.6
  code-quality: 1
  composition: 1
  dependencies: 0.5
  documentation: 0
  i18n: 0
  performance: 0.8571
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 0.24
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - input-documentation
  - keyboard-operability
  - no-known-vulnerabilities
  - required-input-defaults
  - spacing-tokens
  - state-coverage
  - test-existence
  - theme-compatibility
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:IconButtonNestedSlottable
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:LinkButton
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:LinkButton
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:ButtonNestedSlottable
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:ButtonNestedSlottable
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 5f2fbdede803
---

# IconButtonNestedSlottable

[← all components](../../README.md) · 42.4 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title IconButtonNestedSlottable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["IconButtonNestedSlottable"]{0.500, 0.240, 0.600, 0.000, 0.000, 0.857, 1.000, 0.500, 0.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Button                2 styles, 2 hardcoded
└─ Slot.Root
   └─ Slot.Slottable  text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Button** — 2 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Button | — | _not audited_ |
| Slot.Root | `radix-ui` | _not audited_ |
| Slot.Slottable | `radix-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title IconButtonNestedSlottable
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconButtonNestedSlottable · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonNestedSlottable · repo/ssr-testing: [0.82, 0.46]
    LinkButton · repo/ssr-testing +1 tied: [0.77, 0.59]
    ButtonNestedSlottable · repo/ssr-testing +1 tied: [0.51, 0.51]
    ScrollingList.SkipButton: [0.17, 0.87]
    NavProgressBar: [0.12, 0.68]
    NormalCancelBtn +1 tied: [0.11, 0.69]
    Page: [0.08, 0.48]
    Slider.Value: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [IconButtonNestedSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) |
| 0.17 | 2 | [LinkButton · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-linkbutton.md), [LinkButton · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) |
| 0.21 | 2 | [ButtonNestedSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md), [ButtonNestedSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) |
| 0.26 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.27 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.27 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.27 | 1 | [Page](repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.27 | 1 | [Slider.Value](../leboncoin-spark-web/spark-ui-components-slider-value.md) |
| 0.27 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.28 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.28 | 1 | [Meter.Track](../leboncoin-spark-web/spark-ui-components-meter-track.md) |
| 0.28 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.28 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.28 | 2 | [LinkSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md), [LinkSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-linkslottable.md) |
| 0.28 | 3 | [CheckboxBubbleInput](../radix-ui-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md), [RadioBubbleInput](../radix-ui-primitives/radix-ui-react-radio-group-radiobubbleinput.md), [SwitchBubbleInput](../radix-ui-primitives/radix-ui-react-switch-switchbubbleinput.md) |
| 0.28 | 11 | [NzAvatarGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklistbutton.md), [NzContent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcontent.md), [NzFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfooter.md), [NzFormSplit](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.28 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.28 | 1 | [NzFormItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitem.md) |
| 0.29 | 1 | [ScrollAreaThumb](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.29 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.29 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.29 | 2 | [CheckboxIndicator](../radix-ui-primitives/radix-ui-react-checkbox-checkboxindicator.md), [RadioIndicator](../radix-ui-primitives/radix-ui-react-radio-group-radioindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/slot/client.tsx`
- Read on 2026-12-02
- Fingerprint `5f2fbdede803`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
