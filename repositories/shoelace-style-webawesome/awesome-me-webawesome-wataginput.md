---
component: shoelace-style/webawesome#packages/webawesome/src/components/tag-input/tag-input.ts:WaTagInput
name: WaTagInput
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 75.26
dimensions:
  accessibility: 0.9655
  api-design: 0.7746
  code-quality: 0.6531
  composition: 0.8
  dependencies: 0.5
  documentation: 0.5
  i18n: 0.8
  performance: 0.1667
  resilience: 0.6
  security: 0.8261
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - changelog
  - edge-case-coverage
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - form-integration
  - import-hygiene
  - loading-state-handling
  - no-known-vulnerabilities
  - no-raw-markup
  - pluralization
  - semantic-elements
  - simple-functions
  - small-files
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/input/input.ts:WaInput
  - shoelace-style/webawesome#packages/webawesome/src/components/textarea/textarea.ts:WaTextarea
  - shoelace-style/webawesome#packages/webawesome/src/components/otp-input/otp-input.ts:WaOtpInput
  - shoelace-style/webawesome#packages/webawesome/src/components/number-input/number-input.ts:WaNumberInput
  - shoelace-style/webawesome#packages/webawesome/src/components/switch/switch.ts:WaSwitch
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: cfecf4623b8f
---

# WaTagInput

[← all components](../../README.md) · 75.3 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaTagInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaTagInput"]{0.966, 1.000, 0.775, 0.500, 0.831, 0.167, 0.653, 0.500, 0.800, 0.600, 0.800, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 9 | 97% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 77% |
| Documentation | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 3 of 6 | 65%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 60% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 23 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Complexity | Code Quality | 30% | No function in the component is too complex to follow. | The most complex function scores 24 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| File size | Code Quality | 47% | The component is small enough to read in one sitting. | The component is 619 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Semantic elements | Accessibility | 67% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 212291 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 40889 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 4 deep: 2 interactive, 3 shown only under a condition, and 5 places where it accepts other content. Read from the source code; the component was never run.

```text
label             aria-hidden="(dynamic)"
└─ slot           text from prop  ·  slot: label
div
├─ slot           slot: start
├─ span           name "tagInputKeyboardHelp"  ·  when readonly is false
├─ div            name "label"  ·  text from i18n  ·  when tags has items  ·  onKeydown  ·  role="list"  ·  aria-labelledby="label"
├─ input          onKeydown onFocus onBlur  ·  aria-describedby="hint"  ·  aria-invalid="(dynamic)"
├─ button         when isClearVisible is true  ·  aria-label="(dynamic)"
│  └─ slot        slot: clear-icon
│     └─ wa-icon
└─ slot           slot: end
slot              text from prop  ·  slot: hint  ·  aria-hidden="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaTagInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaTagInput: [0.93, 0.50] radius: 8, color: #1a7f37
    WaInput: [0.82, 0.51]
    WaTextarea: [0.62, 0.26]
    WaOtpInput: [0.55, 0.33]
    WaNumberInput: [0.53, 0.54]
    WaSwitch: [0.22, 0.59]
    WaCheckbox: [0.22, 0.36]
    WaSelect: [0.12, 0.18]
    WaSlider: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [WaInput](awesome-me-webawesome-wainput.md) |
| 0.35 | 1 | [WaTextarea](awesome-me-webawesome-watextarea.md) |
| 0.37 | 1 | [WaOtpInput](awesome-me-webawesome-waotpinput.md) |
| 0.38 | 1 | [WaNumberInput](awesome-me-webawesome-wanumberinput.md) |
| 0.48 | 1 | [WaSwitch](awesome-me-webawesome-waswitch.md) |
| 0.48 | 1 | [WaCheckbox](awesome-me-webawesome-wacheckbox.md) |
| 0.52 | 1 | [WaSelect](awesome-me-webawesome-waselect.md) |
| 0.53 | 1 | [WaSlider](awesome-me-webawesome-waslider.md) |
| 0.53 | 1 | [WaRadioGroup](awesome-me-webawesome-waradiogroup.md) |
| 0.55 | 1 | [WaTimeInput](awesome-me-webawesome-watimeinput.md) |
| 0.55 | 1 | [WaKnownDate](awesome-me-webawesome-waknowndate.md) |
| 0.58 | 1 | [WaDropdownItem](awesome-me-webawesome-wadropdownitem.md) |
| 0.58 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.59 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.60 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.60 | 1 | [WaCarousel](awesome-me-webawesome-wacarousel.md) |
| 0.61 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.61 | 1 | [WaColorPicker](awesome-me-webawesome-wacolorpicker.md) |
| 0.61 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.63 | 1 | [WaButton](awesome-me-webawesome-wabutton.md) |
| 0.63 | 1 | [WaDetails](awesome-me-webawesome-wadetails.md) |
| 0.63 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.63 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.64 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.64 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.64 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.64 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.64 | 1 | [NzInputWrapper](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) |
| 0.65 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.65 | 1 | [WaLightbox](awesome-me-webawesome-walightbox.md) |
| 0.65 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.65 | 1 | [WaRadio](awesome-me-webawesome-waradio.md) |
| 0.66 | 1 | [NzInputNumber](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) |
| 0.66 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.67 | 1 | [NzQRCode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcode.md) |
| 0.67 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.67 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.67 | 1 | [DemoCodeTabs](../huntabyte-bits-ui/docs-democodetabs.md) |
| 0.67 | 1 | [WaIcon](awesome-me-webawesome-waicon.md) |
| 0.67 | 1 | [WaOption](awesome-me-webawesome-waoption.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/tag-input/tag-input.ts`
- Read on 2026-12-02
- Fingerprint `cfecf4623b8f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
