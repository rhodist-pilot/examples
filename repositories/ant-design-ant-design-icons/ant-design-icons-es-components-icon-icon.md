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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: viewBox, component, ariaLabel, spin, rotate, className, color, tabIndex, onClick, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
