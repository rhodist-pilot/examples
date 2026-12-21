---
name: FocusGuard
repository: mui/base-ui
source: utils/FocusGuard.mjs
framework: React
written or installed: installed
author: MUI Team
score: 74.99
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - semantic elements
  - style overrides
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FocusGuard

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FocusGuard
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["FocusGuard"]{0.5000, 1.0000, 1.0000, 0.0000, 0.8572, 0.9167, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["FocusGuard"] --> u0["FloatingPortal"]
  c --> u1["NavigationMenuTrigger"]
  c --> u2["NavigationMenuViewport"]
  c --> u3["ToastViewport"]
```

**Components built on FocusGuard**

- [FloatingPortal](base-ui-react-floatingportal.md)
- [NavigationMenuTrigger](base-ui-react-navigationmenutrigger.md)
- [NavigationMenuViewport](base-ui-react-navigationmenuviewport.md)
- [ToastViewport](base-ui-react-toastviewport.md)

## Similarity

```mermaid
quadrantChart
    title FocusGuard
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FocusGuard: [0.93, 0.50] radius: 8, color: #1a7f37
    WaNumberTicker: [0.57, 0.51]
    WaCounter: [0.54, 0.55]
    ComboboxInternalDismissButton: [0.48, 0.61]
    NavigationMenuViewport: [0.47, 0.56]
    CartBadge: [0.45, 0.34]
    AlertDialog.Portal: [0.43, 0.38]
    Dialog.Portal: [0.43, 0.38]
    DialogPortal: [0.43, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaNumberTicker](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberticker.md) | @awesome.me/webawesome | Lit | 75.8 | Both are text. Both have text that can be hidden and show content. | Only this one has text that can take focus. Only WaNumberTicker can appear only sometimes. |
| [WaCounter](../rhodist-pilot-webawesome/awesome-me-webawesome-wacounter.md) | @awesome.me/webawesome | Lit | 78.2 | Both are text. Both have text that can be hidden and show content. | Only this one has text that can take focus. Only WaCounter can appear only sometimes, and has room for content. |
| [ComboboxInternalDismissButton](base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both are text. Both have text that can take focus and show content. | Only this one has text that can be hidden. Only ComboboxInternalDismissButton has text that can carry a label and be pressed. |
| [NavigationMenuViewport](base-ui-react-navigationmenuviewport.md) | @base-ui/react | React | 78.5 | Both have text that can take focus, be hidden and show content. | Only NavigationMenuViewport can react to focus and appear only sometimes. Not found in NavigationMenuViewport: what it is for. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both are text. Both have text that can be hidden and show content. | Only this one has text that can take focus. Only CartBadge can appear only sometimes, has text that can carry a label, and has room for content in text. |
| [AlertDialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-portal.md) | @spark-ui/components | React | 67.6 | Both have text that can take focus, be hidden and show content. | Only AlertDialog.Portal can appear elsewhere on the page and appear only sometimes, and has text that can control another part. Not found in AlertDialog.Portal: what it is for. |
| [Dialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-dialog-portal.md) | @spark-ui/components | React | 67.6 | Both have text that can take focus, be hidden and show content. | Only Dialog.Portal can appear elsewhere on the page and appear only sometimes, and has text that can control another part. Not found in Dialog.Portal: what it is for. |
| [DialogPortal](base-ui-react-dialogportal.md) | @base-ui/react | React | 89.3 | Both have text that can take focus, be hidden and show content. | Only DialogPortal can appear elsewhere on the page and appear only sometimes, and has text that can control another part. Not found in DialogPortal: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
