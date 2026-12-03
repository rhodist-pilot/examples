---
component: shoelace-style/webawesome#packages/webawesome/src/components/select/select.ts:WaSelect
name: WaSelect
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 71.07
dimensions:
  accessibility: 0.9328
  api-design: 0.7078
  code-quality: 0.5206
  composition: 0.7
  dependencies: 0.5
  documentation: 0.2857
  i18n: 1
  performance: 0.1667
  resilience: 0.5
  security: 0.8261
  testing: 0.8615
  token-compliance: 1
  versioning: 1
findings: 20
failing:
  - changelog
  - component-description
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - focus-management
  - import-hygiene
  - input-naming
  - loading-state-handling
  - no-known-vulnerabilities
  - no-raw-markup
  - semantic-elements
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/time-input/time-input.ts:WaTimeInput
  - shoelace-style/webawesome#packages/webawesome/src/components/input/input.ts:WaInput
  - shoelace-style/webawesome#packages/webawesome/src/components/textarea/textarea.ts:WaTextarea
  - shoelace-style/webawesome#packages/webawesome/src/components/tag-input/tag-input.ts:WaTagInput
  - shoelace-style/webawesome#packages/webawesome/src/components/number-input/number-input.ts:WaNumberInput
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 899344b7bce3
---

# WaSelect

[← all components](../../README.md) · 71.1 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaSelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaSelect"]{0.933, 1.000, 0.708, 0.286, 0.862, 0.167, 0.521, 0.500, 1.000, 0.500, 0.700, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 10 | 93% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 86% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 3 of 6 | 52%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 70% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: getTag (event). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 34 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 12% | The component is small enough to read in one sitting. | The component is 826 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Focus management | Accessibility | 33% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Semantic elements | Accessibility | 75% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 247764 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 46487 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 56% | The component delivers 77.6 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

19 elements, nested 7 deep: 4 interactive, 2 shown only under a condition, and 8 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ label                   aria-hidden="(dynamic)"
│  └─ slot                 text from prop  ·  slot: label
├─ div
│  └─ wa-popup
│     ├─ div               slot: anchor  ·  onKeydown
│     │  ├─ slot           slot: start
│     │  ├─ input          name "label"  ·  onFocus  ·  aria-invalid="(dynamic)"  ·  aria-controls="listbox"  ·  aria-expanded="(dynamic)"  ·  aria-haspopup="listbox"  ·  aria-labelledby="label"  ·  aria-disabled="(dynamic)"  ·  aria-describedby="hint"  ·  role="combobox"
│     │  ├─ div            text from prop  ·  when multiple is true and hasUpdated is true
│     │  ├─ input          onFocus  ·  aria-hidden="true"
│     │  ├─ button         when hasClearIcon is true  ·  aria-label="(dynamic)"
│     │  │  └─ slot        slot: clear-icon
│     │  │     └─ wa-icon
│     │  ├─ slot           slot: end
│     │  └─ slot           slot: expand-icon
│     │     └─ wa-icon
│     └─ div               name "label"  ·  role="listbox"  ·  aria-expanded="(dynamic)"  ·  aria-multiselectable="(dynamic)"  ·  aria-labelledby="label"
│        └─ slot           slot: default
└─ slot                    text from prop  ·  slot: hint  ·  aria-hidden="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-popup** — Rhodist could not tell what kind of element \<wa-popup> is.
- (!) **input** — Interactive, with no accessible name.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (!) **div** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTimeInput: [0.82, 0.60]
    WaInput: [0.40, 0.81]
    WaTextarea: [0.28, 0.58]
    WaTagInput: [0.25, 0.80]
    WaNumberInput: [0.16, 0.84]
    WaOtpInput: [0.12, 0.64]
    WaKnownDate: [0.08, 0.90]
    WaSwitch: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [WaTimeInput](awesome-me-webawesome-watimeinput.md) |
| 0.48 | 1 | [WaInput](awesome-me-webawesome-wainput.md) |
| 0.51 | 1 | [WaTextarea](awesome-me-webawesome-watextarea.md) |
| 0.52 | 1 | [WaTagInput](awesome-me-webawesome-wataginput.md) |
| 0.53 | 1 | [WaNumberInput](awesome-me-webawesome-wanumberinput.md) |
| 0.54 | 1 | [WaOtpInput](awesome-me-webawesome-waotpinput.md) |
| 0.55 | 1 | [WaKnownDate](awesome-me-webawesome-waknowndate.md) |
| 0.55 | 1 | [WaSwitch](awesome-me-webawesome-waswitch.md) |
| 0.57 | 1 | [WaCheckbox](awesome-me-webawesome-wacheckbox.md) |
| 0.57 | 1 | [WaSlider](awesome-me-webawesome-waslider.md) |
| 0.58 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.58 | 1 | [WaColorPicker](awesome-me-webawesome-wacolorpicker.md) |
| 0.59 | 1 | [WaRadioGroup](awesome-me-webawesome-waradiogroup.md) |
| 0.59 | 1 | [WaDetails](awesome-me-webawesome-wadetails.md) |
| 0.61 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.62 | 1 | [WaLightbox](awesome-me-webawesome-walightbox.md) |
| 0.63 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.64 | 1 | [WaDrawer](awesome-me-webawesome-wadrawer.md) |
| 0.65 | 1 | [WaCarousel](awesome-me-webawesome-wacarousel.md) |
| 0.65 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.66 | 1 | [WaDropdownItem](awesome-me-webawesome-wadropdownitem.md) |
| 0.66 | 1 | [WaDropdown](awesome-me-webawesome-wadropdown.md) |
| 0.66 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.67 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.67 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.68 | 1 | [WaPopover](awesome-me-webawesome-wapopover.md) |
| 0.68 | 1 | [WaTabGroup](awesome-me-webawesome-watabgroup.md) |
| 0.68 | 1 | [WaDialog](awesome-me-webawesome-wadialog.md) |
| 0.69 | 1 | [NzInputNumber](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) |
| 0.69 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.69 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.69 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.70 | 1 | [NzInputWrapper](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) |
| 0.70 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.70 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.71 | 1 | [WaRadio](awesome-me-webawesome-waradio.md) |
| 0.71 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.71 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.71 | 1 | [WaButton](awesome-me-webawesome-wabutton.md) |
| 0.72 | 1 | [WaOption](awesome-me-webawesome-waoption.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/select/select.ts`
- Read on 2026-12-02
- Fingerprint `899344b7bce3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
