---
name: Toaster
repository: wobsoriano/svelte-sonner
source: dist/Toaster.svelte
framework: Svelte
written or installed: installed
author: sorianorobertc@gmail.com
score: 67.37
findings:
  - border tokens
  - color tokens
  - component description
  - element access
  - empty state handling
  - error containment
  - few hardcoded values
  - few inputs
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - rtl layout awareness
  - shadow tokens
  - small files
  - spacing tokens
  - ssr compatibility
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - typography tokens
very similar components: none
component version: 1.2.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Toaster

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toaster
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Toaster"]{1.0000, 0.4150, 0.5165, 0.4202, 1.0000, 0.8781, 1.0000, 0.0000, 0.3530, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Right-to-left layout.** The layout has 31 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Design Token Compliance

- **Hardcoded values.** The styles contain 28 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._
- **Shadow tokens.** Some shadows are hardcoded, so they won't change with the design system. Use design tokens for shadows. _Effort: small._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Token fallbacks.** The styles have 116 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: class, onblur, onfocus, onmouseenter, onmousemove, onmouseleave, ondragend, onpointerdown, onpointerup. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 34 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: onblur (event), onfocus (event), onmouseenter (event), onmousemove (event), onmouseleave (event), ondragend (event), onpointerdown (event), onpointerup (event). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 439 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Performance

- **Style size.** The component's styles are 18.8 KB, over the size budget. Remove unused and duplicate styles. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 67.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CloseIcon"] --> c["Toaster"]
  p1["ErrorIcon"] --> c
  p2["InfoIcon"] --> c
  p3["SuccessIcon"] --> c
  p4["Toast"] --> c
  p5["WarningIcon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Toaster
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toaster: [0.93, 0.50] radius: 8, color: #1a7f37
    Toast: [0.37, 0.54]
    ToastProvider: [0.36, 0.69]
    A11yToast: [0.35, 0.34]
    ToastViewport: [0.32, 0.67]
    A11yCombobox: [0.28, 0.37]
    WaCarousel: [0.28, 0.56]
    A11yProgressTracker: [0.28, 0.37]
    OneSlidePerMove: [0.27, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toast](svelte-sonner-toast.md) | svelte-sonner | Svelte | 69.7 | Both have a list item that can announce changes, take drag and drop, take focus and react to hover. | This one is a region and Toast is a list item. Only this one has a list that can take drag and drop, be pressed and react to hover. |
| [ToastProvider](../rhodist-pilot-spark-web/spark-ui-components-toastprovider.md) | @spark-ui/components | React | 78.6 | Both are regions. Both can react to focus, and have a region that can announce changes, take focus and carry a label. | Only this one has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. Only ToastProvider has a region that can react to focus, react to hover and be pressed. |
| [A11yToast](../rhodist-pilot-spark-web/spark-a11ytoast.md) | spark | React | 57.5 | Both are regions. Both can react to focus, and have a region that can announce changes, take focus and carry a label. | Only this one has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. Only A11yToast has a region that can react to focus, react to hover and be pressed. |
| [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) | @base-ui/react | React | 77.4 | Both are regions. Both can react to focus, and have a region that can announce changes, take focus and carry a label. | Only this one has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. Only ToastViewport has a region that can react to focus, react to hover and be pressed. |
| [A11yCombobox](../rhodist-pilot-spark-web/spark-a11ycombobox.md) | spark | React | 59.7 | Both are regions. Both can announce changes and react to focus, and have a button that can show content and be pressed. | Only this one has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. Only A11yCombobox has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. |
| [WaCarousel](../rhodist-pilot-webawesome/awesome-me-webawesome-wacarousel.md) | @awesome.me/webawesome | Lit | 71.1 | Both are regions. Both have a region that can carry a label, and have a button that can carry a label, show content and be pressed. | Only this one has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. Only WaCarousel has a tab list that can control another part, and has a tab that can carry a label and respond to keys. |
| [A11yProgressTracker](../rhodist-pilot-spark-web/spark-a11yprogresstracker.md) | spark | React | 59.7 | Both are regions. Both can be hidden, have a button that can carry a label and be pressed, and have a button in a list item. | Only this one has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. Only A11yProgressTracker has a list item that can mark the current item, has a list that can show content, and has text that can be hidden. |
| [OneSlidePerMove](../rhodist-pilot-spark-web/spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both can announce changes, and have a button that can carry a label, show content and be pressed. | Only this one has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. Only OneSlidePerMove has a region that can show content, and has a button that can announce changes and show that it is busy. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
