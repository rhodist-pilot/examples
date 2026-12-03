---
component: shoelace-style/webawesome#packages/webawesome/src/components/dropdown-item/dropdown-item.ts:WaDropdownItem
name: WaDropdownItem
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 72.85
dimensions:
  accessibility: 0.8974
  api-design: 0.9333
  code-quality: 0.8322
  composition: 0.625
  dependencies: 0.5
  documentation: 0.2449
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 0.8696
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - focus-management
  - import-hygiene
  - loading-state-handling
  - no-known-vulnerabilities
  - semantic-elements
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/radio/radio.ts:WaRadio
  - shoelace-style/webawesome#packages/webawesome/src/components/checkbox/checkbox.ts:WaCheckbox
  - shoelace-style/webawesome#packages/webawesome/src/components/step/step.ts:WaStep
  - shoelace-style/webawesome#packages/webawesome/src/components/checkbox-group/checkbox-group.ts:WaCheckboxGroup
  - shoelace-style/webawesome#packages/webawesome/src/components/switch/switch.ts:WaSwitch
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 465296beb035
---

# WaDropdownItem

[← all components](../../README.md) · 72.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaDropdownItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaDropdownItem"]{0.897, 1.000, 0.933, 0.245, 0.800, 0.167, 0.832, 0.500, 0.500, 0.625, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 9 | 90% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 93% |
| Documentation | 0.10 | 70% | 1 of 6 | 24%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 83% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Semantic elements | Accessibility | 33% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Focus management | Accessibility | 67% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 141404 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 15% | Gzipped bundle is 27678 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

13 elements, nested 3 deep: 2 interactive, 5 shown only under a condition, and 5 places where it accepts other content. Read from the source code; the component was never run.

```text
wa-dropdown-item  aria-checked="(dynamic)"  ·  aria-disabled="(dynamic)"  ·  role="menuitem"  ·  aria-haspopup="menu"  ·  aria-expanded="false"
├─ a              when href is true  ·  aria-hidden="true"
├─ wa-icon        when type is 'checkbox'
├─ span
│  └─ slot        slot: icon
├─ span
│  └─ slot        slot: default
├─ span
│  └─ slot        slot: details
├─ wa-icon        when hasSubmenu is true
├─ div            when hasSubmenu is true  ·  role="menu"  ·  aria-orientation="vertical"
│  └─ slot        slot: submenu
└─ slot           slot: submenu  ·  when hasSubmenu is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **wa-dropdown-item** — Responds to pointer input but not to the keyboard.
- (!) **a** — Interactive, with no accessible name.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaDropdownItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaDropdownItem: [0.93, 0.50] radius: 8, color: #1a7f37
    WaRadio: [0.82, 0.84]
    WaCheckbox: [0.36, 0.54]
    WaStep: [0.25, 0.90]
    WaCheckboxGroup: [0.18, 0.69]
    WaSwitch: [0.12, 0.74]
    WaRadioGroup: [0.11, 0.56]
    WaPopup: [0.09, 0.16]
    WaCopyButton: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.44 | 1 | [WaRadio](awesome-me-webawesome-waradio.md) |
| 0.49 | 1 | [WaCheckbox](awesome-me-webawesome-wacheckbox.md) |
| 0.50 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.50 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.51 | 1 | [WaSwitch](awesome-me-webawesome-waswitch.md) |
| 0.51 | 1 | [WaRadioGroup](awesome-me-webawesome-waradiogroup.md) |
| 0.51 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.51 | 1 | [WaCopyButton](awesome-me-webawesome-wacopybutton.md) |
| 0.51 | 1 | [WaZoomableFrame](awesome-me-webawesome-wazoomableframe.md) |
| 0.51 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.52 | 1 | [WaOption](awesome-me-webawesome-waoption.md) |
| 0.53 | 1 | [WaButton](awesome-me-webawesome-wabutton.md) |
| 0.53 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.53 | 1 | [WaPage](awesome-me-webawesome-wapage.md) |
| 0.54 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.54 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.54 | 1 | [NzInputWrapper](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) |
| 0.54 | 1 | [WaDetails](awesome-me-webawesome-wadetails.md) |
| 0.54 | 1 | [WaCarousel](awesome-me-webawesome-wacarousel.md) |
| 0.54 | 1 | [WaRating](awesome-me-webawesome-warating.md) |
| 0.54 | 1 | [WaToastItem](awesome-me-webawesome-watoastitem.md) |
| 0.55 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.55 | 1 | [WaTextarea](awesome-me-webawesome-watextarea.md) |
| 0.55 | 1 | [NzCodeBox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcodebox.md) |
| 0.55 | 1 | [WaTooltip](awesome-me-webawesome-watooltip.md) |
| 0.56 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.56 | 2 | [Button · @fixture/calibration-lit](../acme-design-system/fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](../acme-design-system/fixture-calibration-webcomponents-button.md) |
| 0.56 | 1 | [NzSegmentedItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) |
| 0.56 | 1 | [WaInput](awesome-me-webawesome-wainput.md) |
| 0.56 | 1 | [WaPopover](awesome-me-webawesome-wapopover.md) |
| 0.56 | 1 | [WaIcon](awesome-me-webawesome-waicon.md) |
| 0.56 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.56 | 1 | [WaDrawer](awesome-me-webawesome-wadrawer.md) |
| 0.56 | 1 | [NzAutocompleteOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzautocompleteoption.md) |
| 0.56 | 1 | [Button · @fixture/calibration-vue](../acme-design-system/fixture-calibration-vue-button.md) |
| 0.56 | 1 | [WaNumberInput](awesome-me-webawesome-wanumberinput.md) |
| 0.57 | 1 | [WaKnownDate](awesome-me-webawesome-waknowndate.md) |
| 0.57 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.57 | 1 | [WaDropdown](awesome-me-webawesome-wadropdown.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/dropdown-item/dropdown-item.ts`
- Read on 2026-12-02
- Fingerprint `465296beb035`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
