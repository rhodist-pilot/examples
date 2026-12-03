---
component: rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:LinkSlottable
name: LinkSlottable
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 45.49
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 1
  composition: 0.75
  dependencies: 0.5
  documentation: 0
  i18n: 0.3333
  performance: 0.8571
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 0.24
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - no-known-vulnerabilities
  - spacing-tokens
  - state-coverage
  - test-existence
  - theme-compatibility
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:LinkSlottable
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:ButtonSlottable
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:ButtonSlottable
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:ButtonNestedSlottable
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:ButtonNestedSlottable
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: f8fd4a481ddc
---

# LinkSlottable

[← all components](../../README.md) · 45.5 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title LinkSlottable
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["LinkSlottable"]{0.240, 0.600, 0.000, 0.000, 0.857, 1.000, 0.500, 0.333, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 33%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: asChild. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: asChild. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Translatable text | Internationalization | 33% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Comp
├─ span            name "left"
├─ Slot.Slottable  text from prop
└─ span            name "right"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Slot.Slottable | `radix-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [LinkSlottable](repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md) | identical |

## How it compares

```mermaid
quadrantChart
    title LinkSlottable
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    LinkSlottable · repo/ssr-testing +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonSlottable · repo/ssr-testing +1 tied: [0.82, 0.51]
    ButtonNestedSlottable · repo/ssr-testing +1 tied: [0.69, 0.48]
    CheckboxIndicator +1 tied: [0.57, 0.65]
    Button · repo/ssr-testing +3 tied: [0.41, 0.51]
    IconButtonNestedSlottable: [0.35, 0.42]
    NavProgressBar: [0.11, 0.65]
    NzStatisticContentValue: [0.11, 0.79]
    Avatar.Action: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [LinkSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md) |
| 0.18 | 2 | [ButtonSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md), [ButtonSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonslottable.md) |
| 0.19 | 2 | [ButtonNestedSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md), [ButtonNestedSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) |
| 0.20 | 2 | [CheckboxIndicator](../radix-ui-primitives/radix-ui-react-checkbox-checkboxindicator.md), [RadioIndicator](../radix-ui-primitives/radix-ui-react-radio-group-radioindicator.md) |
| 0.22 | 4 | [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-button.md), [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-button.md), [Link · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md), [Link · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) |
| 0.23 | 1 | [IconButtonNestedSlottable](repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) |
| 0.25 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.25 | 1 | [NzStatisticContentValue](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.25 | 1 | [Avatar.Action](../leboncoin-spark-web/spark-ui-components-avatar-action.md) |
| 0.26 | 1 | [VisuallyHidden](../leboncoin-spark-web/spark-ui-components-visuallyhidden.md) |
| 0.26 | 1 | [Page](repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.26 | 2 | [Collapsible.Content](../leboncoin-spark-web/spark-ui-components-collapsible-content.md), [Collapsible.Trigger](../leboncoin-spark-web/spark-ui-components-collapsible-trigger.md) |
| 0.27 | 1 | [Meter.Track](../leboncoin-spark-web/spark-ui-components-meter-track.md) |
| 0.27 | 1 | [LinkBox.Link](../leboncoin-spark-web/spark-ui-components-linkbox-link.md) |
| 0.27 | 1 | [Menu.SubmenuTrigger](../leboncoin-spark-web/spark-ui-components-menu-submenutrigger.md) |
| 0.27 | 1 | [SwitchThumb](../radix-ui-primitives/radix-ui-react-switch-switchthumb.md) |
| 0.27 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.27 | 1 | [SliderBubbleInput](../radix-ui-primitives/radix-ui-react-slider-sliderbubbleinput.md) |
| 0.28 | 1 | [ScrollAreaThumb](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.28 | 1 | [TabsContent](../radix-ui-primitives/radix-ui-react-tabs-tabscontent.md) |
| 0.28 | 3 | [CheckboxProvider](../radix-ui-primitives/radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](../radix-ui-primitives/radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](../radix-ui-primitives/radix-ui-react-switch-switchprovider.md) |
| 0.28 | 1 | [MenuItemIndicator](../radix-ui-primitives/radix-ui-react-menu-menuitemindicator.md) |
| 0.28 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.28 | 1 | [Tag](../leboncoin-spark-web/spark-ui-components-tag.md) |
| 0.28 | 1 | [ScrollAreaScrollbar](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.28 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/slot/server.tsx`
- Read on 2026-12-02
- Fingerprint `f8fd4a481ddc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
