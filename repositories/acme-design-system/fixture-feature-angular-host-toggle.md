---
component: acme/design-system#feature-angular-host/src/toggle/toggle.component.ts:Toggle
name: Toggle
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.3.0
score: 94.58
dimensions:
  accessibility: 0.8929
  api-design: 0.9375
  code-quality: 1
  composition: 0.8
  dependencies: 1
  documentation: 1
  i18n: 1
  performance: 1
  resilience: 1
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 5
failing:
  - controlled-uncontrolled-support
  - edge-case-coverage
  - form-integration
  - semantic-elements
  - visual-regression-baseline
similar:
  - acme/design-system#feature-webcomponents-host/src/Toggle/Toggle.ts:Toggle
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:SparkSwitch
  - acme/design-system#calibration-angular/src/button/button.component.ts:Button
  - acme/design-system#src/Switch/Switch.tsx:Switch
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/SwitchExamples.kt:SwitchPair
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 528f9e1e3305
---

# Toggle

[← all components](../../README.md) · 94.6 · angular · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Toggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toggle"]{0.893, 1.000, 0.938, 1.000, 0.831, 1.000, 1.000, 1.000, 1.000, 1.000, 0.800, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 9 | 89% |
| Design Token Compliance | 0.12 | 60% | 8 of 8 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 94% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 3 of 3 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
acme-toggle    onKeydown  ·  role="switch"  ·  aria-checked="(dynamic)"  ·  aria-disabled="(dynamic)"  ·  aria-label="(dynamic)"  ·  17 styles, 5 hardcoded
├─ span        aria-hidden="true"  ·  6 styles, 2 hardcoded
│  └─ span     3 styles
└─ ng-content  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **acme-toggle** — 5 hardcoded style values that could come from design tokens.
- (~) **span** — 2 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Toggle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Toggle · fixture/feature-angular-host: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle · fixture/feature-webcomponents-host: [0.82, 0.49]
    SparkSwitch: [0.26, 0.40]
    Button · fixture/calibration-angular: [0.24, 0.51]
    Switch · acme/react: [0.21, 0.10]
    SwitchPair: [0.18, 0.25]
    Button · fixture/calibration-vue: [0.13, 0.53]
    Button · fixture/calibration-lit +1 tied: [0.08, 0.51]
    SwitchLabelled: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [Toggle · @fixture/feature-webcomponents-host](fixture-feature-webcomponents-host-toggle.md) |
| 0.41 | 1 | [SparkSwitch](../leboncoin-spark-android/spark-sparkswitch.md) |
| 0.41 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.42 | 1 | [Switch · @acme/react](acme-react-switch.md) |
| 0.42 | 1 | [SwitchPair](../leboncoin-spark-android/spark-catalog-switchpair.md) |
| 0.43 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.44 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.44 | 1 | [SwitchLabelled](../leboncoin-spark-android/spark-switchlabelled.md) |
| 0.44 | 1 | [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) |
| 0.45 | 1 | [TextFieldIconToggleButton](../leboncoin-spark-android/spark-textfieldicontogglebutton.md) |
| 0.45 | 1 | [ConfiguredSwitch](../leboncoin-spark-android/spark-catalog-configuredswitch.md) |
| 0.45 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.45 | 1 | [SwitchTrigger](../radix-ui-primitives/radix-ui-react-switch-switchtrigger.md) |
| 0.46 | 1 | [Checkbox](acme-react-checkbox.md) |
| 0.46 | 1 | [SparkIconToggleButton](../leboncoin-spark-android/spark-sparkicontogglebutton.md) |
| 0.46 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.47 | 2 | [Standalone](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch · spark](../leboncoin-spark-android/spark-switch.md) |
| 0.47 | 1 | [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) |
| 0.47 | 1 | [Button · acme-button-views](acme-button-views-button.md) |
| 0.47 | 5 | [IconToggleButtonContrast](../leboncoin-spark-android/spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](../leboncoin-spark-android/spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](../leboncoin-spark-android/spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](../leboncoin-spark-android/spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](../leboncoin-spark-android/spark-icontogglebuttontinted.md) |
| 0.47 | 1 | [Field](fixture-feature-lit-base-class-field.md) |
| 0.48 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.48 | 1 | [Card](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.48 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.48 | 2 | [FilledIconToggleButton](../leboncoin-spark-android/spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](../leboncoin-spark-android/spark-filledtonalicontogglebutton.md) |
| 0.48 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.48 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.48 | 1 | [TabList](acme-react-tablist.md) |
| 0.48 | 1 | [TextLinkButton](../leboncoin-spark-android/spark-textlinkbutton.md) |
| 0.48 | 1 | [OutlinedIconToggleButton](../leboncoin-spark-android/spark-outlinedicontogglebutton.md) |
| 0.49 | 1 | [IconToggleButton](../leboncoin-spark-android/spark-icontogglebutton.md) |
| 0.49 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.49 | 1 | [HelperText](../leboncoin-spark-android/spark-catalog-helpertext.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-angular-host/src/toggle/toggle.component.ts`
- Read on 2026-12-02
- Fingerprint `528f9e1e3305`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
