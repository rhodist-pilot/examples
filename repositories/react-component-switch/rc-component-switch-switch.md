---
name: Switch
repository: react-component/switch
source: es/index.js
framework: React
written or installed: installed
owner: none
score: 78.48
findings:
  - component description
  - few inputs
  - form integration
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - tree shakability
very similar components: none
component version: 1.0.4
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Switch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Switch"]{1.0000, 1.0000, 0.7500, 0.0000, 0.6667, 1.0000, 1.0000, 1.0000, 0.3750, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, prefixCls, disabled, checkedChildren, unCheckedChildren, onChange, onKeyDown, onClick, tabIndex, checked, defaultChecked, loadingIcon, style, title, styles, classNames. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 35.0 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: checkedChildren (slot), unCheckedChildren (slot), loadingIcon (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.

## Similarity

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Switch: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle · fixture/feature-webcomponents-host: [0.68, 0.78]
    Toggle · fixture/feature-angular-host: [0.60, 0.80]
    ReactSwitch: [0.58, 0.42]
    IconToggleButton: [0.58, 0.63]
    ConfiguredSwitch: [0.57, 0.32]
    SvelteSwitch: [0.57, 0.48]
    SwitchLabelled: [0.56, 0.71]
    SwitchTrigger: [0.55, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toggle · @fixture/feature-webcomponents-host](../rhodist-pilot-known-components/fixture-feature-webcomponents-host-toggle.md) | @fixture/feature-webcomponents-host | Web Components | 95.5 | Both are switches. Both have a switch that can respond to keys, be disabled, be pressed and change a value. | Only this one has a switch that can show content, and has text that can show content. Only Toggle · @fixture/feature-webcomponents-host has a switch that can take focus and carry a label. |
| [Toggle · @fixture/feature-angular-host](../rhodist-pilot-known-components/fixture-feature-angular-host-toggle.md) | @fixture/feature-angular-host | Angular | 96.2 | Both are switches. Both have a switch that can respond to keys, show content, be disabled and be pressed. | Only this one has text that can show content, and has text in a switch. Only Toggle · @fixture/feature-angular-host has a switch that can take focus and carry a label, and has text that can be hidden. |
| [ReactSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-reactswitch.md) | @fixture/feature-stated-role | React | 73.9 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only this one has a switch that can respond to keys and be disabled, and has text that can show content. |
| [IconToggleButton](../rhodist-pilot-spark-android/spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can show content, be disabled, change a value and be on or off. | Only this one has a switch that can respond to keys and be pressed, and has text that can show content. Only IconToggleButton has room for content in a switch. |
| [ConfiguredSwitch](../rhodist-pilot-spark-android/spark-catalog-configuredswitch.md) | spark-catalog | Jetpack Compose | 67.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off, and have text that can show content. | Only this one has a switch that can respond to keys and be pressed, and has text in a switch. Only ConfiguredSwitch can appear only sometimes, and has text and room for content. |
| [SvelteSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-svelteswitch.md) | @fixture/feature-stated-role | Svelte | 77.6 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only this one has a switch that can respond to keys and be disabled, and has text that can show content. Only SvelteSwitch has room for content in a switch. |
| [SwitchLabelled](../rhodist-pilot-spark-android/spark-switchlabelled.md) | spark | Jetpack Compose | 91.0 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can respond to keys and be pressed, and has text in a switch. Only SwitchLabelled has room for content. |
| [SwitchTrigger](../rhodist-pilot-primitives/radix-ui-react-switch-switchtrigger.md) | @radix-ui/react-switch | React | 66.1 | Both are switches. Both have a switch that can show content, be disabled, be pressed and change a value. | Only this one has a switch that can respond to keys, has text that can show content, and has text in a switch. Only SwitchTrigger has a switch that can hold a value and be required. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
