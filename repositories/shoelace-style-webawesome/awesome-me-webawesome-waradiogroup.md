---
component: shoelace-style/webawesome#packages/webawesome/src/components/radio-group/radio-group.ts:WaRadioGroup
name: WaRadioGroup
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 73.73
dimensions:
  accessibility: 0.875
  api-design: 0.8952
  code-quality: 0.8667
  composition: 0.625
  dependencies: 0.5
  documentation: 0.2857
  i18n: 1
  performance: 0.1667
  resilience: 0.5
  security: 0.8261
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - boolean-input-hygiene
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - labels-from-page
  - loading-state-handling
  - no-known-vulnerabilities
  - no-raw-markup
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/switch/switch.ts:WaSwitch
  - shoelace-style/webawesome#packages/webawesome/src/components/textarea/textarea.ts:WaTextarea
  - shoelace-style/webawesome#packages/webawesome/src/components/checkbox/checkbox.ts:WaCheckbox
  - shoelace-style/webawesome#packages/webawesome/src/components/rating/rating.ts:WaRating
  - shoelace-style/webawesome#packages/webawesome/src/components/slider/slider.ts:WaSlider
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 426c1abfae1f
---

# WaRadioGroup

[← all components](../../README.md) · 73.7 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaRadioGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaRadioGroup"]{0.875, 1.000, 0.895, 0.286, 0.800, 0.167, 0.867, 0.500, 1.000, 0.500, 0.625, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 8 | 88% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 90% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 87% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Boolean inputs | API Design | 67% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: withHint / withLabel. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 156413 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 5% | Gzipped bundle is 29667 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
fieldset    name "label"  ·  onKeydown  ·  role="radiogroup"  ·  aria-labelledby="label"  ·  aria-describedby="hint"  ·  aria-errormessage="error-message"  ·  aria-orientation="(dynamic)"
├─ label    aria-hidden="(dynamic)"
│  └─ slot  text from prop  ·  slot: label
├─ slot     slot: default
└─ slot     text from prop  ·  slot: hint  ·  aria-hidden="(dynamic)"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaRadioGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaRadioGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    WaSwitch: [0.82, 0.65]
    WaTextarea: [0.43, 0.41]
    WaCheckbox: [0.33, 0.48]
    WaRating: [0.23, 0.34]
    WaSlider: [0.18, 0.29]
    WaColorPicker: [0.14, 0.10]
    WaKnownDate: [0.14, 0.66]
    WaTree: [0.08, 0.28]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [WaSwitch](awesome-me-webawesome-waswitch.md) |
| 0.44 | 1 | [WaTextarea](awesome-me-webawesome-watextarea.md) |
| 0.46 | 1 | [WaCheckbox](awesome-me-webawesome-wacheckbox.md) |
| 0.47 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.47 | 1 | [WaSlider](awesome-me-webawesome-waslider.md) |
| 0.48 | 1 | [WaColorPicker](awesome-me-webawesome-wacolorpicker.md) |
| 0.48 | 1 | [WaKnownDate](awesome-me-webawesome-waknowndate.md) |
| 0.48 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.48 | 1 | [WaOtpInput](awesome-me-webawesome-waotpinput.md) |
| 0.48 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.50 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.50 | 1 | [NzSegmented](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsegmented.md) |
| 0.50 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.51 | 1 | [WaDropdownItem](awesome-me-webawesome-wadropdownitem.md) |
| 0.51 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.52 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.52 | 1 | [WaNumberInput](awesome-me-webawesome-wanumberinput.md) |
| 0.52 | 1 | [WaInput](awesome-me-webawesome-wainput.md) |
| 0.52 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.52 | 1 | [WaOption](awesome-me-webawesome-waoption.md) |
| 0.53 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.53 | 1 | [WaTagInput](awesome-me-webawesome-wataginput.md) |
| 0.53 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.53 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.53 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.54 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.54 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.54 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.54 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.55 | 2 | [Button · @fixture/calibration-lit](../acme-design-system/fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](../acme-design-system/fixture-calibration-webcomponents-button.md) |
| 0.55 | 1 | [WaIcon](awesome-me-webawesome-waicon.md) |
| 0.55 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.55 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.55 | 1 | [Button · @fixture/calibration-vue](../acme-design-system/fixture-calibration-vue-button.md) |
| 0.55 | 1 | [WaPopover](awesome-me-webawesome-wapopover.md) |
| 0.56 | 1 | [WaDetails](awesome-me-webawesome-wadetails.md) |
| 0.56 | 1 | [WaDropdown](awesome-me-webawesome-wadropdown.md) |
| 0.56 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.56 | 1 | [WaRadio](awesome-me-webawesome-waradio.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/radio-group/radio-group.ts`
- Read on 2026-12-02
- Fingerprint `426c1abfae1f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
