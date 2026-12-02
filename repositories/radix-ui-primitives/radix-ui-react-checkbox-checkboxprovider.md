---
component: radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:CheckboxProvider
name: CheckboxProvider
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.4.1
score: 52.16
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.9537
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.9121
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 0.2743
  versioning: null
findings: 16
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - spacing-tokens
  - state-coverage
  - style-overrides
  - theme-compatibility
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:RadioProvider
  - radix-ui/primitives#packages/react/switch/src/switch.tsx:SwitchProvider
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderThumbProvider
  - radix-ui/primitives#packages/react/scroll-area/src/scroll-area.tsx:ScrollAreaCorner
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderBubbleInput
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 638381837b62
---

# CheckboxProvider

[← all components](../../README.md) · 52.2 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CheckboxProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CheckboxProvider"]{0.274, 0.600, 0.071, 0.700, 0.912, 0.954, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 4 of 5 | 91% |
| Code Quality | 0.08 | 70% | 8 of 8 | 95% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeCheckbox. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CheckboxProviderImpl  text from computed
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Checkbox](radix-ui-react-checkbox-checkbox.md) | 58.7 |

## Measures the same as

Rhodist measured this component as identical to 2 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [RadioProvider](radix-ui-react-radio-group-radioprovider.md) | identical |
| [SwitchProvider](radix-ui-react-switch-switchprovider.md) | identical |

## How it compares

```mermaid
quadrantChart
    title CheckboxProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CheckboxProvider +2 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderThumbProvider: [0.82, 0.65]
    ScrollAreaCorner: [0.29, 0.64]
    SliderBubbleInput: [0.21, 0.75]
    CommonGroup: [0.20, 0.90]
    Page · repo/ssr-testing: [0.20, 0.41]
    TabsContent: [0.19, 0.74]
    SwitchGroup: [0.11, 0.79]
    MenuSection: [0.08, 0.81]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 2 | [RadioProvider](radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](radix-ui-react-switch-switchprovider.md) |
| 0.09 | 1 | [SliderThumbProvider](radix-ui-react-slider-sliderthumbprovider.md) |
| 0.16 | 1 | [ScrollAreaCorner](radix-ui-react-scroll-area-scrollareacorner.md) |
| 0.17 | 1 | [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) |
| 0.17 | 1 | [CommonGroup](../leboncoin-spark-ios/sparkcomponentselectioncontrols-commongroup.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.17 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.18 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.18 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.18 | 1 | [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md) |
| 0.18 | 1 | [Legend](../tailwindlabs-headlessui/headlessui-react-legend.md) |
| 0.19 | 1 | [ProgressTrackerTrackView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackertrackview.md) |
| 0.19 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.19 | 2 | [CheckboxIndicator](radix-ui-react-checkbox-checkboxindicator.md), [RadioIndicator](radix-ui-react-radio-group-radioindicator.md) |
| 0.20 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.20 | 4 | [AlertDialogPortal](radix-ui-react-alert-dialog-alertdialogportal.md), [ContextMenuPortal](radix-ui-react-context-menu-contextmenuportal.md), [DropdownMenuPortal](radix-ui-react-dropdown-menu-dropdownmenuportal.md), [MenubarPortal](radix-ui-react-menubar-menubarportal.md) |
| 0.20 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-react-popovergroup.md) |
| 0.20 | 1 | [MenubarMenu](radix-ui-react-menubar-menubarmenu.md) |
| 0.20 | 1 | [DialogPortal](radix-ui-react-dialog-dialogportal.md) |
| 0.20 | 1 | [SparkSegmentedControlItemRenderer](../leboncoin-spark-ios/sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.20 | 1 | [RovingFocusGroup](radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.20 | 1 | [PopoverViewDeprecated](../leboncoin-spark-ios/sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.20 | 2 | [SparkSegmentedControlItemAccessibilityRenderer](../leboncoin-spark-ios/sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemaccessibilityrenderer.md), [SparkTabItemAccessibilityRenderer](../leboncoin-spark-ios/sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.20 | 1 | [Table.Header](../leboncoin-spark-web/spark-ui-components-table-header.md) |
| 0.20 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.20 | 1 | [GradientColorBar](../ant-design-ant-design/antd-gradientcolorbar.md) |
| 0.21 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.21 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.21 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.21 | 3 | [TextareaGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-leadingicon.md), [TextareaGroup.TrailingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-trailingicon.md), [Upload](../react-component-upload/rc-component-upload-upload.md) |
| 0.21 | 1 | [CarouselImplementation](../leboncoin-spark-web/spark-carouselimplementation.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/checkbox/src/checkbox.tsx`
- Read on 2026-12-02
- Fingerprint `638381837b62`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
