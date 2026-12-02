---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/components-overview/components-overview.component.ts:ComponentsOverview
name: ComponentsOverview
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 52.49
dimensions:
  accessibility: 0.85
  api-design: 1
  code-quality: 0.9375
  composition: 0.6
  dependencies: 1
  documentation: 0.1
  i18n: 0.1633
  performance: 1
  resilience: 0
  security: 0.8696
  testing: 0
  token-compliance: 0.0444
  versioning: null
findings: 24
failing:
  - border-tokens
  - color-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-hardcoded-values
  - form-integration
  - import-hygiene
  - labels-from-page
  - loading-state-handling
  - pluralization
  - shadow-tokens
  - spacing-tokens
  - state-coverage
  - test-existence
  - text-overflow-handling
  - theme-compatibility
  - translatable-text
  - typography-tokens
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - leboncoin/spark-web#e2e/a11y/pages/LinkBox.tsx:A11yLinkBox
  - leboncoin/spark-web#e2e/a11y/pages/Accordion.tsx:A11yAccordion
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/header/header.component.ts:Header
  - leboncoin/spark-web#e2e/a11y/pages/Popover.tsx:A11yPopover
  - leboncoin/spark-web#e2e/a11y/pages/Drawer.tsx:A11yDrawer
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fb48ce133dc3
---

# ComponentsOverview

[← all components](../../README.md) · 52.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComponentsOverview
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ComponentsOverview"]{0.850, 0.044, 1.000, 0.100, 0.000, 1.000, 0.938, 1.000, 0.163, 0.000, 0.600, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 85% |
| Design Token Compliance | 0.12 | 60% | 0 of 7 | 4%, below threshold |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 3 | 16%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Shadow tokens | Design Token Compliance | 0% | Every shadow value that a design token could carry comes from one. | Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Translatable text | Internationalization | 29% | Every piece of text the component shows can be translated. | Wrap the 4 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Hardcoded values | Design Token Compliance | 40% | The component's styles carry few values that a token change cannot reach. | Reduce the total hardcoded style values (15 found). Each one is a value that cannot respond to a token change. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 11 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

25 elements, nested 9 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section
├─ h1                        text from computed
├─ section
│  ├─ p                      name "是 Ant Design 的 Angular 实现，为网页开发提供高质量的 UI 组件。"  ·  when language is 'zh'
│  │  └─ span
│  │     └─ code             name "ng-zorro-antd"
│  └─ p                      name "is an Angular UI library, follows Ant Design sp…"  ·  when language is not 'zh'
│     └─ span
│        └─ code             name "ng-zorro-antd"
└─ section
   ├─ nz-divider
   ├─ nz-affix
   │  └─ nz-input-wrapper    9 styles, 9 hardcoded
   │     ├─ input
   │     └─ nz-icon
   ├─ nz-divider
   └─ div                    1 styles, 1 hardcoded
      ├─ h3                  text from prop
      │  └─ nz-tag           text from prop
      └─ div
         └─ div
            └─ a
               └─ nz-card
                  └─ div
                     └─ img
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **p** — Text written directly into the component, not through translation.
- (i) **code** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **code** — Text written directly into the component, not through translation.
- (~) **nz-divider** — Rhodist could not tell what kind of element \<nz-divider> is.
- (~) **nz-affix** — Rhodist could not tell what kind of element \<nz-affix> is.
- (~) **nz-input-wrapper** — Rhodist could not tell what kind of element \<nz-input-wrapper> is.
- (~) **nz-input-wrapper** — 9 hardcoded style values that could come from design tokens.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-divider** — Rhodist could not tell what kind of element \<nz-divider> is.
- (~) **div** — 1 hardcoded style value that could come from design tokens.
- (~) **nz-tag** — Rhodist could not tell what kind of element \<nz-tag> is.
- (~) **nz-card** — Rhodist could not tell what kind of element \<nz-card> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ComponentsOverview
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComponentsOverview: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yLinkBox: [0.82, 0.84]
    A11yAccordion: [0.71, 0.90]
    Header: [0.71, 0.86]
    A11yPopover: [0.34, 0.65]
    A11yDrawer: [0.33, 0.65]
    A11yCollapsible: [0.31, 0.79]
    A11yFileUpload: [0.15, 0.61]
    A11yTabs: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [A11yLinkBox](../leboncoin-spark-web/spark-a11ylinkbox.md) |
| 0.38 | 1 | [A11yAccordion](../leboncoin-spark-web/spark-a11yaccordion.md) |
| 0.38 | 1 | [Header](ng-zorro-antd-header.md) |
| 0.39 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.39 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.39 | 1 | [A11yCollapsible](../leboncoin-spark-web/spark-a11ycollapsible.md) |
| 0.40 | 1 | [A11yFileUpload](../leboncoin-spark-web/spark-a11yfileupload.md) |
| 0.40 | 1 | [A11yTabs](../leboncoin-spark-web/spark-a11ytabs.md) |
| 0.41 | 1 | [Footer](ng-zorro-antd-footer.md) |
| 0.41 | 1 | [MultipleElements · playground-vue](../tailwindlabs-headlessui/playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.41 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.41 | 1 | [NavBottom](ng-zorro-antd-navbottom.md) |
| 0.41 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.41 | 2 | [AvatarDemoLinkPreview](../huntabyte-bits-ui/docs-avatardemolinkpreview.md), [LinkPreviewDemo](../huntabyte-bits-ui/docs-linkpreviewdemo.md) |
| 0.41 | 1 | [App](ng-zorro-antd-app.md) |
| 0.42 | 1 | [A11yDropdown](../leboncoin-spark-web/spark-a11ydropdown.md) |
| 0.42 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.42 | 1 | [A11yTextLink](../leboncoin-spark-web/spark-a11ytextlink.md) |
| 0.42 | 1 | [A11yFormField](../leboncoin-spark-web/spark-a11yformfield.md) |
| 0.42 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) |
| 0.42 | 1 | [Layout](../rhodist-pilot-primitives/repo-ssr-testing-layout.md) |
| 0.42 | 1 | [ComponentMeta](ng-zorro-antd-componentmeta.md) |
| 0.42 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.42 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.43 | 1 | [A11yCheckbox](../leboncoin-spark-web/spark-a11ycheckbox.md) |
| 0.43 | 1 | [A11yProgressTracker](../leboncoin-spark-web/spark-a11yprogresstracker.md) |
| 0.43 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.43 | 1 | [MultipleElements · playground-vue](../tailwindlabs-headlessui/playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) |
| 0.43 | 1 | [CardTimer](../huntabyte-bits-ui/docs-cardtimer.md) |
| 0.43 | 1 | [CardAir](../huntabyte-bits-ui/docs-cardair.md) |
| 0.43 | 1 | [A11yRadioGroup](../leboncoin-spark-web/spark-a11yradiogroup.md) |
| 0.43 | 1 | [A11yCard](../leboncoin-spark-web/spark-a11ycard.md) |
| 0.43 | 1 | [A11yCircularMeter](../leboncoin-spark-web/spark-a11ycircularmeter.md) |
| 0.43 | 1 | [Home](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.43 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.43 | 1 | [A11ySelect](../leboncoin-spark-web/spark-a11yselect.md) |
| 0.43 | 1 | [CommandPaletteWithGroups](../tailwindlabs-headlessui/playground-vue-commandpalettewithgroups.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/components-overview/components-overview.component.ts`
- Read on 2026-12-02
- Fingerprint `fb48ce133dc3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
