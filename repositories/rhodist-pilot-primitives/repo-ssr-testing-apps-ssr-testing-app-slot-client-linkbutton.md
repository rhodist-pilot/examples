---
component: rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:LinkButton
name: LinkButton
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 50.04
dimensions:
  accessibility: 0.5
  api-design: 1
  code-quality: 1
  composition: 0.375
  dependencies: 0.5
  documentation: 0
  i18n: 1
  performance: 0.8571
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.24
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - keyboard-operability
  - no-known-vulnerabilities
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - theme-compatibility
  - usage-examples
  - usage-guidance
similar:
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:LinkButton
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:IconButtonNestedSlottable
  - ant-design/ant-design#components/date-picker/PickerButton.tsx:PickerButton
  - ant-design/ant-design#components/color-picker/components/PanelPresets.tsx:PanelPresets
  - rhodist-pilot/primitives#apps/ssr-testing/app/scroll-area/page.tsx:Page
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c1338f4c5d2c
---

# LinkButton

[← all components](../../README.md) · 50.0 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title LinkButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["LinkButton"]{0.500, 0.240, 1.000, 0.000, 0.000, 0.857, 1.000, 0.500, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Button
└─ Link  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Button | — | _not audited_ |
| Link | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [LinkButton](repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) | identical |

## How it compares

```mermaid
quadrantChart
    title LinkButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    LinkButton · repo/ssr-testing +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonNestedSlottable · repo/ssr-testing: [0.82, 0.35]
    PickerButton: [0.47, 0.90]
    PanelPresets: [0.46, 0.66]
    Page · repo/ssr-testing: [0.33, 0.30]
    CloseButton: [0.30, 0.77]
    CheckboxProvider +2 tied: [0.15, 0.53]
    IconButtonNestedSlottable · repo/ssr-testing: [0.12, 0.27]
    Steps: [0.08, 0.81]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [LinkButton · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) |
| 0.17 | 1 | [IconButtonNestedSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-iconbuttonnestedslottable.md) |
| 0.22 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.22 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.23 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.24 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.25 | 3 | [CheckboxProvider](../radix-ui-primitives/radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](../radix-ui-primitives/radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](../radix-ui-primitives/radix-ui-react-switch-switchprovider.md) |
| 0.26 | 1 | [IconButtonNestedSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) |
| 0.26 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.26 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.26 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.26 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slider-page-page.md) |
| 0.27 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.27 | 3 | [CheckboxBubbleInput](../radix-ui-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md), [RadioBubbleInput](../radix-ui-primitives/radix-ui-react-radio-group-radiobubbleinput.md), [SwitchBubbleInput](../radix-ui-primitives/radix-ui-react-switch-switchbubbleinput.md) |
| 0.27 | 1 | [ProgressTrackerTrackView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackertrackview.md) |
| 0.27 | 2 | [DialogForm](../leboncoin-spark-web/spark-dialogform.md), [DrawerForm](../leboncoin-spark-web/spark-drawerform.md) |
| 0.27 | 1 | [ScrollAreaCorner](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareacorner.md) |
| 0.27 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.28 | 1 | [FieldRoot](../mui-base-ui/base-ui-react-fieldroot.md) |
| 0.28 | 14 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 8 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 14. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/slot/client.tsx`
- Read on 2026-12-02
- Fingerprint `c1338f4c5d2c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
