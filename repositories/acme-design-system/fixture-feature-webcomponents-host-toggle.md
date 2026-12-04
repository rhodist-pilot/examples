---
component: acme/design-system#feature-webcomponents-host/src/Toggle/Toggle.ts:Toggle
name: Toggle
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.3.0
score: 93.61
dimensions:
  accessibility: 0.88
  api-design: 1
  code-quality: 1
  composition: 0.6
  dependencies: 1
  documentation: 1
  i18n: 1
  performance: 1
  resilience: 1
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 5
failing:
  - composed-content
  - edge-case-coverage
  - form-integration
  - semantic-elements
  - visual-regression-baseline
similar:
  - acme/design-system#feature-angular-host/src/toggle/toggle.component.ts:Toggle
  - radix-ui/primitives#packages/react/switch/src/switch.tsx:SwitchTrigger
  - radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:CheckboxTrigger
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:RadioTrigger
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/SwitchConfigurator.kt:ConfiguredSwitch
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: afb04a18c2d8
---

# Toggle

[← all components](../../README.md) · 93.6 · web-component · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Toggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toggle"]{0.880, 1.000, 1.000, 1.000, 0.800, 1.000, 1.000, 1.000, 1.000, 1.000, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 8 | 88% |
| Design Token Compliance | 0.12 | 60% | 6 of 6 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
acme-toggle  onKeydown  ·  role="switch"  ·  aria-checked="(dynamic)"  ·  aria-disabled="(dynamic)"  ·  aria-label="(dynamic)"
└─ span      11 styles, 3 hardcoded
   └─ span   2 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **span** — 3 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Toggle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Toggle · fixture/feature-webcomponents-host: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle · fixture/feature-angular-host: [0.82, 0.51]
    SwitchTrigger: [0.55, 0.24]
    CheckboxTrigger: [0.13, 0.25]
    RadioTrigger: [0.12, 0.26]
    ConfiguredSwitch: [0.10, 0.26]
    Switch: [0.09, 0.10]
    Field: [0.09, 0.45]
    CloseIconButton: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [Toggle · @fixture/feature-angular-host](fixture-feature-angular-host-toggle.md) |
| 0.36 | 1 | [SwitchTrigger](../radix-ui-primitives/radix-ui-react-switch-switchtrigger.md) |
| 0.42 | 1 | [CheckboxTrigger](../radix-ui-primitives/radix-ui-react-checkbox-checkboxtrigger.md) |
| 0.42 | 1 | [RadioTrigger](../radix-ui-primitives/radix-ui-react-radio-group-radiotrigger.md) |
| 0.42 | 1 | [ConfiguredSwitch](../leboncoin-spark-android/spark-catalog-configuredswitch.md) |
| 0.42 | 1 | [Switch](acme-react-switch.md) |
| 0.42 | 1 | [Field](fixture-feature-lit-base-class-field.md) |
| 0.42 | 1 | [CloseIconButton](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-chips-chip-46e1f63c-closeiconbutton.md) |
| 0.43 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.43 | 1 | [ConfigedCheckbox](../leboncoin-spark-android/spark-catalog-configedcheckbox.md) |
| 0.44 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.44 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.44 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.44 | 1 | [ButtonContainerView](../leboncoin-spark-ios/sparkcomponentbutton-buttoncontainerview.md) |
| 0.44 | 1 | [ToastView](../leboncoin-spark-ios/sparkdemo-toastview.md) |
| 0.44 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.44 | 1 | [SliderThumbTrigger](../radix-ui-primitives/radix-ui-react-slider-sliderthumbtrigger.md) |
| 0.44 | 1 | [CheckboxSample](../leboncoin-spark-android/spark-catalog-checkboxsample.md) |
| 0.44 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.44 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.44 | 1 | [RadioButton](../tusen-ai-naive-ui/naive-ui-radiobutton.md) |
| 0.44 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.44 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.44 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.44 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.45 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.45 | 1 | [VerticalAlignmentExample](../leboncoin-spark-android/spark-catalog-verticalalignmentexample.md) |
| 0.45 | 1 | [Radio](../tusen-ai-naive-ui/naive-ui-radio.md) |
| 0.45 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.45 | 1 | [IconButton](../leboncoin-spark-android/spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.45 | 1 | [SparkSwitch](../leboncoin-spark-android/spark-sparkswitch.md) |
| 0.45 | 1 | [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) |
| 0.45 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.45 | 1 | [TableSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableselectioncheckbox.md) |
| 0.45 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.45 | 2 | [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkbutton.md), [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-webcomponents-host/src/Toggle/Toggle.ts`
- Read on 2026-12-04
- Fingerprint `afb04a18c2d8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
