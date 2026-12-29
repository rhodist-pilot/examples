---
name: Icon
repository: wobsoriano/svelte-sonner
source: dist/Icon.svelte
framework: Svelte
written or installed: installed
author: sorianorobertc@gmail.com
score: 79.4
findings:
  - component description
  - composed content
  - element access
  - few todos
  - input documentation
  - style overrides
very similar components: none
component version: 1.2.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Icon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Icon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Icon"]{1.0000, 0.8000, 0.0000, 1.0000, 0.9833, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: type. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Icon: [0.93, 0.50] radius: 8, color: #1a7f37
    Arrow: [0.37, 0.55]
    ChangePriority: [0.26, 0.20]
    MobileMenuIcon: [0.26, 0.26]
    Remove: [0.26, 0.33]
    Background: [0.25, 0.21]
    StopLoadingIcon: [0.25, 0.25]
    Accessibility: [0.25, 0.56]
    Accessibility16Filled: [0.25, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Arrow](../rhodist-pilot-primitives/radix-ui-react-arrow-arrow.md) | @radix-ui/react-arrow | React | 82.7 | Both are icons. Both can appear only sometimes, and have an icon that can draw a picture. | Only Arrow has an icon that can show content. |
| [ChangePriority](../rhodist-pilot-bits-ui/docs-changepriority.md) | docs | Svelte | 61.5 | Both are icons. Both have an icon that can draw a picture. | Only this one can appear only sometimes. |
| [MobileMenuIcon](../rhodist-pilot-bits-ui/docs-mobilemenuicon.md) | docs | Svelte | 64.8 | Both are icons. Both have an icon that can draw a picture. | Only this one can appear only sometimes. |
| [Remove](../rhodist-pilot-naive-ui/naive-ui-remove.md) | naive-ui | Vue | 68.9 | Both are icons. Both have an icon that can draw a picture. | Only this one can appear only sometimes. |
| [Background](../xyflow-xyflow/xyflow-react-background.md) | @xyflow/react | React | 62.1 | Both are icons. Both can appear only sometimes and draw a picture, and have an icon. | Only Background can appear elsewhere on the page. |
| [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) | @ant-design/x | React | 64.2 | Both are icons. Both have an icon that can draw a picture. | Only this one can appear only sometimes. Only StopLoadingIcon can show content. |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both are icons. Both have an icon that can draw a picture. | Only this one can appear only sometimes. Only Accessibility has an icon that can show content. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can draw a picture. | Only this one can appear only sometimes. Only Accessibility16Filled has an icon that can show content. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
