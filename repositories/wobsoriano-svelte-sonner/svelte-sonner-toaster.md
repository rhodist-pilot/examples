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
rhodist version: source-28849daf2d67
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Right-to-left layout.** Replace the 31 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 10 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Design Token Compliance

- **Hardcoded values.** Reduce the total hardcoded style values (28 found). Each one is a value that cannot respond to a token change. _Effort: small._
- **Shadow tokens.** Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. _Effort: small._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Token resolution safety.** 116 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class, onblur, onfocus, onmouseenter, onmousemove, onmouseleave, ondragend, onpointerdown, onpointerup. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 34 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: onblur (event), onfocus (event), onmouseenter (event), onmousemove (event), onmouseleave (event), ondragend (event), onpointerdown (event), onpointerup (event). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 439 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Performance

- **Style footprint.** The styles weigh 18785 bytes. Remove unused styles, consolidate duplicates, and use token references instead of repeated literals. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 67376 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
