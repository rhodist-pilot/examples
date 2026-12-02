---
component: ant-design/ant-design#components/affix/index.tsx:Affix
name: Affix
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 73.51
dimensions:
  accessibility: 1
  api-design: 0.8333
  code-quality: 0.7494
  composition: 1
  dependencies: 1
  documentation: 0.2698
  i18n: 0.6667
  performance: 0.5
  resilience: 0.25
  security: 1
  testing: 0.3385
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - interaction-tests
  - lint-compliance
  - null-tolerance
  - simple-functions
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/float-button/BackTop.tsx:BackTop
  - ant-design/ant-design#components/button/ButtonGroup.tsx:Button.Group
  - mui/base-ui#drawer/viewport/DrawerViewport.mjs:DrawerViewport
  - ant-design/ant-design#components/spin/Indicator/index.tsx:Indicator
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlide.tsx:Carousel.Slide
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9efa21157eeb
---

# Affix

[← all components](../../README.md) · 73.5 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Affix
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Affix"]{1.000, 1.000, 0.833, 0.270, 0.339, 0.500, 0.749, 1.000, 0.667, 0.250, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 1 of 6 | 27%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 34%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 75% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Complexity | Code Quality | 5% | No function in the component is too complex to follow. | The most complex function scores 29 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input documentation | Documentation | 44% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: style, prefixCls, className, rootClassName, children. |
| Lint violations | Code Quality | 55% | The component's code meets the organization's lint rules. | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/affix/index.tsx:210` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'addListeners', and 'removeListeners' |
| `components/affix/index.tsx:222` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'addListeners', and 'removeListeners' |
| `components/affix/index.tsx:227` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'updatePosition' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 5 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
ResizeObserver
└─ div                   text from computed
   ├─ div                when affixStyle is true  ·  aria-hidden="true"
   └─ div
      └─ ResizeObserver  text from prop
         └─ children     text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ResizeObserver | `@rc-component/resize-observer` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Anchor](antd-anchor.md) | 65.9 |

## How it compares

```mermaid
quadrantChart
    title Affix
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Affix: [0.93, 0.50] radius: 8, color: #1a7f37
    BackTop: [0.82, 0.48]
    Button.Group: [0.52, 0.55]
    DrawerViewport: [0.34, 0.12]
    Indicator: [0.29, 0.10]
    Carousel.Slide: [0.19, 0.79]
    NzAlertMarquee: [0.11, 0.89]
    SilentUploader: [0.08, 0.15]
    Combobox.Group +2 tied: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.29 | 1 | [Button.Group](antd-button-group.md) |
| 0.31 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.31 | 1 | [Indicator](antd-indicator.md) |
| 0.32 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.33 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.33 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.33 | 3 | [Combobox.Group](../leboncoin-spark-web/spark-ui-components-combobox-group.md), [Dropdown.Group](../leboncoin-spark-web/spark-ui-components-dropdown-group.md), [Select.Group](../leboncoin-spark-web/spark-ui-components-select-group.md) |
| 0.33 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.33 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.33 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.33 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.33 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.33 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.33 | 1 | [App](antd-app.md) |
| 0.33 | 2 | [CircularMeter.Value](../leboncoin-spark-web/spark-ui-components-circularmeter-value.md), [Progress.Value](../leboncoin-spark-web/spark-ui-components-progress-value.md) |
| 0.33 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.33 | 1 | [Avatar.Group](antd-avatar-group.md) |
| 0.33 | 1 | [ToastProvider](../leboncoin-spark-web/spark-ui-components-toastprovider.md) |
| 0.33 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.33 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.33 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |
| 0.34 | 1 | [FileUpload.Trigger](../leboncoin-spark-web/spark-ui-components-fileupload-trigger.md) |
| 0.34 | 1 | [NzTextareaCount](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztextareacount.md) |
| 0.34 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.34 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.34 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.34 | 1 | [Result](antd-result.md) |
| 0.34 | 2 | [Table.BulkBarClearButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.34 | 1 | [Carousel](antd-carousel.md) |
| 0.35 | 1 | [CircularMeter.Label](../leboncoin-spark-web/spark-ui-components-circularmeter-label.md) |
| 0.35 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.35 | 1 | [Table.BulkBar](../leboncoin-spark-web/spark-ui-components-table-bulkbar.md) |
| 0.35 | 1 | [MotionWrapper](antd-motionwrapper.md) |
| 0.35 | 1 | [Combobox.Portal](../leboncoin-spark-web/spark-ui-components-combobox-portal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/affix/index.tsx`
- Read on 2026-12-02
- Fingerprint `9efa21157eeb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
