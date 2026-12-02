---
component: shoelace-style/webawesome#packages/webawesome/src/components/checkbox/checkbox.ts:WaCheckbox
name: WaCheckbox
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 77.63
dimensions:
  accessibility: 0.8636
  api-design: 0.9184
  code-quality: 0.8969
  composition: 0.5
  dependencies: 1
  documentation: 0.2449
  i18n: 1
  performance: 0.2445
  resilience: 0.5
  security: 0.8261
  testing: 0.8615
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - changelog
  - component-description
  - error-containment
  - few-runtime-dependencies
  - form-integration
  - import-hygiene
  - labels-from-page
  - loading-state-handling
  - no-raw-markup
  - small-bundle
  - small-compressed-bundle
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/switch/switch.ts:WaSwitch
  - shoelace-style/webawesome#packages/webawesome/src/components/otp-input/otp-input.ts:WaOtpInput
  - shoelace-style/webawesome#packages/webawesome/src/components/textarea/textarea.ts:WaTextarea
  - shoelace-style/webawesome#packages/webawesome/src/components/known-date/known-date.ts:WaKnownDate
  - shoelace-style/webawesome#packages/webawesome/src/components/number-input/number-input.ts:WaNumberInput
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 470c7043d093
---

# WaCheckbox

[← all components](../../README.md) · 77.6 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaCheckbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaCheckbox"]{0.864, 1.000, 0.918, 0.245, 0.862, 0.244, 0.897, 1.000, 1.000, 0.500, 0.500, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 92% |
| Documentation | 0.10 | 70% | 1 of 6 | 24%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 86% |
| Performance | 0.05 | 60% | 1 of 5 | 24%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 90% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 146154 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Compressed bundle size | Performance | 13% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 28099 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
label
├─ span
│  ├─ input    aria-checked="(dynamic)"  ·  aria-describedby="hint"
│  └─ wa-icon
└─ slot        slot: default
slot           text from prop  ·  slot: hint  ·  aria-hidden="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaCheckbox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaCheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    WaSwitch: [0.82, 0.90]
    WaOtpInput: [0.37, 0.64]
    WaTextarea: [0.32, 0.55]
    WaKnownDate: [0.24, 0.89]
    WaNumberInput: [0.22, 0.66]
    WaInput: [0.19, 0.65]
    WaRadioGroup: [0.15, 0.51]
    WaRadio: [0.08, 0.87]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [WaSwitch](awesome-me-webawesome-waswitch.md) |
| 0.39 | 1 | [WaOtpInput](awesome-me-webawesome-waotpinput.md) |
| 0.41 | 1 | [WaTextarea](awesome-me-webawesome-watextarea.md) |
| 0.43 | 1 | [WaKnownDate](awesome-me-webawesome-waknowndate.md) |
| 0.44 | 1 | [WaNumberInput](awesome-me-webawesome-wanumberinput.md) |
| 0.44 | 1 | [WaInput](awesome-me-webawesome-wainput.md) |
| 0.46 | 1 | [WaRadioGroup](awesome-me-webawesome-waradiogroup.md) |
| 0.48 | 1 | [WaRadio](awesome-me-webawesome-waradio.md) |
| 0.48 | 1 | [WaTagInput](awesome-me-webawesome-wataginput.md) |
| 0.49 | 1 | [WaDropdownItem](awesome-me-webawesome-wadropdownitem.md) |
| 0.50 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.50 | 1 | [WaSlider](awesome-me-webawesome-waslider.md) |
| 0.51 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.51 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.53 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.53 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.53 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.53 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.53 | 1 | [WaOption](awesome-me-webawesome-waoption.md) |
| 0.53 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.54 | 1 | [WaBreadcrumb](awesome-me-webawesome-wabreadcrumb.md) |
| 0.54 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.54 | 1 | [WaButton](awesome-me-webawesome-wabutton.md) |
| 0.54 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.54 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.54 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.55 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.55 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.55 | 1 | [WaColorPicker](awesome-me-webawesome-wacolorpicker.md) |
| 0.55 | 1 | [WaTimeInput](awesome-me-webawesome-watimeinput.md) |
| 0.55 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.55 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.56 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.56 | 1 | [WaDropdown](awesome-me-webawesome-wadropdown.md) |
| 0.56 | 1 | [WaRandomContent](awesome-me-webawesome-warandomcontent.md) |
| 0.56 | 1 | [Checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.56 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.56 | 1 | [NzSegmentedItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) |
| 0.56 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.56 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/checkbox/checkbox.ts`
- Read on 2026-12-02
- Fingerprint `470c7043d093`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
