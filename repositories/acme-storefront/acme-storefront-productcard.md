---
component: acme/storefront#src/components/ProductCard.vue:ProductCard
name: ProductCard
repository: acme/storefront
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 60.96
dimensions:
  accessibility: 0.7
  api-design: 0.9167
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.2857
  i18n: 0.3333
  performance: 1
  resilience: 0.6667
  security: 0.8696
  testing: 0.3077
  token-compliance: 0.085
  versioning: null
findings: 19
failing:
  - accessibility-tests
  - border-tokens
  - changelog
  - color-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - input-defaults
  - interaction-tests
  - keyboard-operability
  - spacing-tokens
  - state-coverage
  - text-overflow-handling
  - theme-compatibility
  - typography-tokens
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - acme/storefront#src/components/PriceTag.vue:PriceTag
  - NG-ZORRO/ng-zorro-antd#components/qr-code/qrcode-svg.component.ts:NzQrcodeSvg
  - acme/storefront#src/components/PromoBanner.vue:PromoBanner
  - tusen-ai/naive-ui#src/_internal/loading/src/Loading.tsx:Loading
  - tusen-ai/naive-ui#src/upload/src/UploadProgress.tsx:UploadProgress
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0778c71a69b9
---

# ProductCard

[← all components](../../README.md) · 61.0 · vue · acme/storefront

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ProductCard
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ProductCard"]{0.700, 0.085, 0.917, 0.286, 0.308, 1.000, 1.000, 1.000, 0.333, 0.667, 0.750, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 | 70%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 6 | 9%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 33%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
article       6 styles, 6 hardcoded
├─ img        2 styles, 2 hardcoded
├─ h3         text from prop  ·  2 styles, 2 hardcoded
├─ PriceTag
└─ AppButton  text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **article** — 6 hardcoded style values that could come from design tokens.
- (~) **img** — 2 hardcoded style values that could come from design tokens.
- (~) **h3** — 2 hardcoded style values that could come from design tokens.
- (!) **AppButton** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [AppButton](acme-storefront-appbutton.md) | `./AppButton.vue` | 65.4 |
| [PriceTag](acme-storefront-pricetag.md) | `./PriceTag.vue` | 50.8 |

## How it compares

```mermaid
quadrantChart
    title ProductCard
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ProductCard: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag · acme/storefront: [0.82, 0.27]
    NzQrcodeSvg: [0.42, 0.39]
    PromoBanner: [0.18, 0.43]
    Loading: [0.18, 0.74]
    UploadProgress: [0.17, 0.58]
    ButtonGroup: [0.13, 0.10]
    MotionWrapper: [0.08, 0.56]
    NzTreeDropIndicator: [0.08, 0.81]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [PriceTag · @acme/storefront](acme-storefront-pricetag.md) |
| 0.43 | 1 | [NzQrcodeSvg](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcodesvg.md) |
| 0.44 | 1 | [PromoBanner](acme-storefront-promobanner.md) |
| 0.44 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.44 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.44 | 1 | [ButtonGroup](../rhodist-pilot-primitives/repo-ssr-testing-buttongroup.md) |
| 0.44 | 1 | [MotionWrapper](../tusen-ai-naive-ui/naive-ui-motionwrapper.md) |
| 0.44 | 1 | [NzTreeDropIndicator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreedropindicator.md) |
| 0.45 | 1 | [NzTextareaCount](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztextareacount.md) |
| 0.45 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.45 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.45 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.45 | 1 | [IconButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) |
| 0.45 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |
| 0.45 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.45 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.45 | 1 | [NzCountdown](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) |
| 0.45 | 1 | [TransferList](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.45 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.45 | 1 | [Avatar.Action](../leboncoin-spark-web/spark-ui-components-avatar-action.md) |
| 0.45 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.45 | 1 | [ThemingIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-themingicon.md) |
| 0.45 | 2 | [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md), [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkslottable.md) |
| 0.45 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.45 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.45 | 1 | [PriceTag · @fixture/installed-storefront](fixture-installed-storefront-pricetag.md) |
| 0.45 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.45 | 1 | [BaseAnchor](../tusen-ai-naive-ui/naive-ui-baseanchor.md) |
| 0.45 | 1 | [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) |
| 0.45 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.45 | 1 | [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) |
| 0.45 | 1 | [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) |
| 0.45 | 1 | [IconButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-iconbuttonnestedslottable.md) |
| 0.46 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.46 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.46 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.46 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.46 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/components/ProductCard.vue`
- Read on 2026-12-02
- Fingerprint `0778c71a69b9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
