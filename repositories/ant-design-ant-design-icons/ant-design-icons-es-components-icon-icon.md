---
name: Icon
repository: ant-design/ant-design-icons
source: es/components/Icon.js
framework: React
written or installed: installed
owner: none
score: 79.38
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - simple functions
very similar components: none
component version: 6.3.4
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Icon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Icon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Icon"]{0.8800, 1.0000, 0.8333, 0.0000, 0.9286, 0.9750, 1.0000, 1.0000, 0.3000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: viewBox, component, ariaLabel, spin, rotate, className, color, tabIndex, onClick, children. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.4 KB of code from outside its repository, most of it from clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Icon.js:1`: '\_extends' is a function.

## Similarity

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Icon: [0.93, 0.50] radius: 8, color: #1a7f37
    AccountBookFilled: [0.53, 0.36]
    AccountBookOutlined: [0.53, 0.36]
    AccountBookTwoTone: [0.53, 0.36]
    AimOutlined: [0.53, 0.36]
    AlertFilled: [0.53, 0.36]
    AlertOutlined: [0.53, 0.36]
    AlertTwoTone: [0.53, 0.36]
    AlibabaOutlined: [0.53, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccountBookFilled](ant-design-icons-accountbookfilled.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus and be pressed. | Only this one has an icon that can be hidden, show content and draw a picture. Only AccountBookFilled has an image that can carry a label. |
| [AccountBookOutlined](ant-design-icons-accountbookoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus and be pressed. | Only this one has an icon that can be hidden, show content and draw a picture. Only AccountBookOutlined has an image that can carry a label. |
| [AccountBookTwoTone](ant-design-icons-accountbooktwotone.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus and be pressed. | Only this one has an icon that can be hidden, show content and draw a picture. Only AccountBookTwoTone has an image that can carry a label. |
| [AimOutlined](ant-design-icons-aimoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus and be pressed. | Only this one has an icon that can be hidden, show content and draw a picture. Only AimOutlined has an image that can carry a label. |
| [AlertFilled](ant-design-icons-alertfilled.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus and be pressed. | Only this one has an icon that can be hidden, show content and draw a picture. Only AlertFilled has an image that can carry a label. |
| [AlertOutlined](ant-design-icons-alertoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus and be pressed. | Only this one has an icon that can be hidden, show content and draw a picture. Only AlertOutlined has an image that can carry a label. |
| [AlertTwoTone](ant-design-icons-alerttwotone.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus and be pressed. | Only this one has an icon that can be hidden, show content and draw a picture. Only AlertTwoTone has an image that can carry a label. |
| [AlibabaOutlined](ant-design-icons-alibabaoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus and be pressed. | Only this one has an icon that can be hidden, show content and draw a picture. Only AlibabaOutlined has an image that can carry a label. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
