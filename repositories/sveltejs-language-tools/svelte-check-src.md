---
name: Src
repository: sveltejs/language-tools
source: dist/src/index.js
framework: Svelte
written or installed: installed
author: The Svelte Community
score: 65.39
findings:
  - component description
  - element access
  - few runtime dependencies
  - few todos
  - small files
  - style overrides
  - tree shakability
very similar components: none
component version: 4.7.8
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Src

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Src
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["Src"]{1.0000, 0.5000, 0.0000, 0.2857, 0.7833, 1.0000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code, it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 5.0 MB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 628.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 113.0 KB of code from outside its repository, mostly from chokidar, @jridgewell/trace-mapping, @jridgewell/sourcemap-codec. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **File size.** The component is 141628 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 346 errors. Fix each one. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 346</summary>

  - `index.js:846`: 'RAL' is a function.
  - `index.js:1846`: Parameter '\_' is declared but never used.
  - `index.js:1861`: Parameter '\_' is declared but never used.
  - `index.js:2711`: Promise executor functions should not be `async`.
  - `index.js:3095`: 'RIL$1' is a function.
  - `index.js:3364`: Expected expression to be used
  - `index.js:7091`: Expected expression to be used
  - `index.js:7098`: Expected expression to be used
  - `index.js:7105`: Expected expression to be used
  - `index.js:8167`: Catch parameter 'err' is caught but never used.
  - `index.js:8206`: Catch parameter 'e' is caught but never used.
  - `index.js:8211`: Catch parameter 'err' is caught but never used.
  - `index.js:8378`: Catch parameter 'ex' is caught but never used.
  - `index.js:8385`: Catch parameter 'e' is caught but never used.
  - `index.js:8411`: Catch parameter 'ex' is caught but never used.
  - `index.js:8592`: Expected expression to be used
  - `index.js:8593`: Parameter 'exports' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8594`: Expected expression to be used
  - `index.js:8835`: Unnecessary escape character '.'
  - `index.js:11023`: Unexpected control characters
  - `index.js:13830`: Unnecessary escape character '.'
  - `index.js:14012`: Catch parameter 'e' is caught but never used.
  - `index.js:14219`: Expected expression to be used
  - `index.js:14661`: Parameter 'open' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:14898`: Parameter 'options' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:14904`: 11 unexpected commas in middle of array
  - `index.js:15037`: Do not use `new Array(singleArgument)`.
  - `index.js:15041`: Do not use `new Array(singleArgument)`.
  - `index.js:15080`: Do not use `new Array(singleArgument)`.
  - `index.js:15083`: Do not use `new Array(singleArgument)`.
  - `index.js:15268`: Unnecessary escape character '-'
  - `index.js:15268`: Unnecessary escape character '/'
  - `index.js:15472`: Unnecessary escape character '/'
  - `index.js:15693`: Unnecessary escape character '/'
  - `index.js:15709`: Unnecessary escape character '/'
  - `index.js:15974`: Unexpected comma in middle of array
  - `index.js:16106`: Do not use `new Array(singleArgument)`.
  - `index.js:16110`: Do not use `new Array(singleArgument)`.
  - `index.js:16149`: Do not use `new Array(singleArgument)`.
  - `index.js:16152`: Do not use `new Array(singleArgument)`.
  - `index.js:16352`: Unnecessary escape character '-'
  - `index.js:16352`: Unnecessary escape character '/'
  - `index.js:16556`: Unnecessary escape character '/'
  - `index.js:16628`: Parameter 'open\_token' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:16628`: Parameter 'previous\_token' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:16637`: Parameter 'current\_token' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:16640`: Parameter 'current\_token' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:16643`: Parameter 'current\_token' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:16643`: Parameter 'open\_token' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:17535`: Unnecessary escape character '^'
  - `index.js:17739`: Unnecessary escape character '!'
  - `index.js:17751`: Unnecessary escape character '/'
  - `index.js:17752`: Unnecessary escape character '@'
  - `index.js:17775`: Parameter 'current\_token' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18175`: Expected expression to be used
  - `index.js:18180`: Unnecessary escape character '"'
  - `index.js:18195`: Unnecessary escape character ':'
  - `index.js:18207`: Unnecessary escape character '#'
  - `index.js:18207`: Prefer String#startsWith over a regex with a caret.
  - `index.js:18210`: Prefer String#startsWith over a regex with a caret.
  - `index.js:18251`: Catch parameter 'e' is caught but never used.
  - `index.js:18369`: Expected expression to be used
  - `index.js:18391`: Expected expression to be used
  - `index.js:18401`: Unnecessary escape character '"'
  - `index.js:18401`: Unnecessary escape character '\\''
  - `index.js:18404`: Unnecessary escape character '"'
  - `index.js:18404`: Unnecessary escape character '\\''
  - `index.js:18592`: Expected expression to be used
  - `index.js:32977`: Catch parameter 'ex' is caught but never used.
  - `index.js:33894`: Catch parameter '\_e' is caught but never used.
  - `index.js:34118`: Found a useless array length check
  - `index.js:34340`: Catch parameter 'e' is caught but never used.
  - `index.js:35217`: Empty fallbacks in spreads are unnecessary
  - `index.js:35372`: Unnecessary escape character '"'
  - `index.js:35918`: Unexpected constant truthiness on the left-hand side of a "&&" expression
  - `index.js:36360`: Catch parameter '\_a' is caught but never used.
  - `index.js:36631`: Expected a conditional expression and instead saw an assignment
  - `index.js:36692`: Expected a conditional expression and instead saw an assignment
  - `index.js:36720`: Expected a conditional expression and instead saw an assignment
  - `index.js:38006`: Expected expression to be used
  - `index.js:38328`: Expected a conditional expression and instead saw an assignment
  - `index.js:38361`: Expected a conditional expression and instead saw an assignment
  - `index.js:38411`: Expected a conditional expression and instead saw an assignment
  - `index.js:38635`: Parameter 'config' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:39064`: Unnecessary escape character '-'
  - `index.js:39108`: Expected a conditional expression and instead saw an assignment
  - `index.js:39114`: Expected a conditional expression and instead saw an assignment
  - `index.js:39314`: Expected expression to be used
  - `index.js:39353`: Expected a conditional expression and instead saw an assignment
  - `index.js:39508`: Expected expression to be used
  - `index.js:39528`: Expected expression to be used
  - `index.js:39530`: Expected expression to be used
  - `index.js:39536`: Expected expression to be used
  - `index.js:39538`: Expected expression to be used
  - `index.js:39814`: Expected expression to be used
  - `index.js:39832`: Expected expression to be used
  - `index.js:39869`: Expected expression to be used
  - `index.js:40277`: Expected expression to be used
  - `index.js:40284`: Expected expression to be used
  - `index.js:40350`: Unnecessary escape character '-'
  - `index.js:40526`: Expected a conditional expression and instead saw an assignment
  - `index.js:40593`: Expected a conditional expression and instead saw an assignment
  - `index.js:40597`: Expected a conditional expression and instead saw an assignment
  - `index.js:40602`: Expected a conditional expression and instead saw an assignment
  - `index.js:41817`: 'RAL$1' is a function.
  - `index.js:41956`: Catch parameter 'error' is caught but never used.
  - `index.js:41970`: Catch parameter '\_a' is caught but never used.
  - `index.js:42008`: this expression is assigned to itself
  - `index.js:42035`: this expression is assigned to itself
  - `index.js:42310`: Unexpected constant truthiness on the left-hand side of a "&&" expression
  - `index.js:42315`: Expected expression to be used
  - `index.js:42323`: Unnecessary escape character '.'
  - `index.js:42323`: Unnecessary escape character '{'
  - `index.js:42324`: Unnecessary escape character '.'
  - `index.js:42326`: Unnecessary escape character '.'
  - `index.js:42373`: Catch parameter 'e' is caught but never used.
  - `index.js:42455`: Catch parameter 'e' is caught but never used.
  - `index.js:42471`: Unnecessary escape character '.'
  - `index.js:42478`: Unnecessary escape character '}'
  - `index.js:42481`: Unnecessary escape character '}'
  - `index.js:42484`: Unnecessary escape character '{'
  - `index.js:42536`: Catch parameter 'e' is caught but never used.
  - `index.js:42662`: Unnecessary escape character '('
  - `index.js:42662`: Unnecessary escape character ')'
  - `index.js:42662`: Unnecessary escape character '{'
  - `index.js:42662`: Unnecessary escape character '{'
  - `index.js:42662`: Unnecessary escape character '}'
  - `index.js:42662`: Unnecessary escape character '}'
  - `index.js:42662`: Unnecessary escape character '\*'
  - `index.js:42662`: Unnecessary escape character '^'
  - `index.js:42662`: Unnecessary escape character '+'
  - `index.js:42663`: Unnecessary escape character '\*'
  - `index.js:42663`: Unnecessary escape character '^'
  - `index.js:42663`: Unnecessary escape character '+'
  - `index.js:42664`: Unnecessary escape character '('
  - `index.js:42664`: Unnecessary escape character ')'
  - `index.js:42664`: Unnecessary escape character '\['
  - `index.js:42665`: Unnecessary escape character '\*'
  - `index.js:42665`: Unnecessary escape character '^'
  - `index.js:42665`: Unnecessary escape character '+'
  - `index.js:42996`: Catch parameter 'e' is caught but never used.
  - `index.js:43013`: Catch parameter 'e' is caught but never used.
  - `index.js:43033`: Catch parameter 'e' is caught but never used.
  - `index.js:43575`: Catch parameter 'e' is caught but never used.
  - `index.js:43801`: Unnecessary escape character '-'
  - `index.js:43801`: Unnecessary escape character ','
  - `index.js:43801`: Unnecessary escape character '?'
  - `index.js:43801`: Unnecessary escape character '.'
  - `index.js:43801`: Unnecessary escape character '('
  - `index.js:43801`: Unnecessary escape character ')'
  - `index.js:43801`: Unnecessary escape character '\['
  - `index.js:43801`: Unnecessary escape character '{'
  - `index.js:43801`: Unnecessary escape character '}'
  - `index.js:43801`: Unnecessary escape character '\*'
  - `index.js:43801`: Unnecessary escape character '#'
  - `index.js:43801`: Unnecessary escape character '^'
  - `index.js:43801`: Unnecessary escape character '+'
  - `index.js:43801`: Unnecessary escape character '|'
  - `index.js:43801`: Unnecessary escape character '$'
  - `index.js:44337`: Unnecessary escape character '+'
  - `index.js:45288`: Unnecessary escape character '.'
  - `index.js:46439`: Unnecessary escape character '-'
  - `index.js:46439`: Unnecessary escape character '-'
  - `index.js:48712`: Catch parameter 'e' is caught but never used.
  - `index.js:49215`: Unnecessary escape character '.'
  - `index.js:49621`: Expected expression to be used
  - `index.js:49982`: Do not use `new Array(singleArgument)`.
  - `index.js:50856`: Parameter 'isRawLink' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:50912`: Catch parameter 'err' is caught but never used.
  - `index.js:50923`: Catch parameter 'err' is caught but never used.
  - `index.js:54372`: 11 unexpected commas in middle of array
  - `index.js:54505`: Do not use `new Array(singleArgument)`.
  - `index.js:54509`: Do not use `new Array(singleArgument)`.
  - `index.js:54548`: Do not use `new Array(singleArgument)`.
  - `index.js:54551`: Do not use `new Array(singleArgument)`.
  - `index.js:54736`: Unnecessary escape character '-'
  - `index.js:54736`: Unnecessary escape character '/'
  - `index.js:54940`: Unnecessary escape character '/'
  - `index.js:55161`: Unnecessary escape character '/'
  - `index.js:55177`: Unnecessary escape character '/'
  - `index.js:100388`: Catch parameter 'e' is caught but never used.
  - `index.js:100640`: Empty fallbacks in spreads are unnecessary
  - `index.js:100765`: Unnecessary escape character '/'
  - `index.js:101149`: Unexpected double comparisons.
  - `index.js:101778`: Expected a conditional expression and instead saw an assignment
  - `index.js:102133`: Do not use `new Array(singleArgument)`.
  - `index.js:103047`: Unnecessary escape character '/'
  - `index.js:103047`: Unnecessary escape character '/'
  - `index.js:103048`: Unnecessary escape character '/'
  - `index.js:103048`: Unnecessary escape character '/'
  - `index.js:106289`: Expected expression to be used
  - `index.js:106432`: Catch parameter 'e' is caught but never used.
  - `index.js:106583`: Catch parameter '\_b' is caught but never used.
  - `index.js:107188`: Catch parameter 'error' is caught but never used.
  - `index.js:107406`: Expected expression to be used
  - `index.js:107765`: Using a spread operator here creates a new array unnecessarily.
  - `index.js:108108`: Parameter '\_' is declared but never used.
  - `index.js:108186`: Parameter '\_' is declared but never used.
  - `index.js:109345`: Unnecessary escape character '.'
  - `index.js:109401`: Expected expression to be used
  - `index.js:110501`: Unnecessary escape character '/'
  - `index.js:110501`: Unnecessary escape character '/'
  - `index.js:110501`: Unnecessary escape character '/'
  - `index.js:110502`: Unnecessary escape character '/'
  - `index.js:110502`: Unnecessary escape character '/'
  - `index.js:110502`: Unnecessary escape character '/'
  - `index.js:110503`: Unnecessary escape character '/'
  - `index.js:110503`: Unnecessary escape character '/'
  - `index.js:110503`: Unnecessary escape character '/'
  - `index.js:110503`: Unnecessary escape character '/'
  - `index.js:110896`: Unnecessary escape character '/'
  - `index.js:111790`: Unnecessary escape character ','
  - `index.js:111790`: Unnecessary escape character ';'
  - `index.js:111790`: Unnecessary escape character ':'
  - `index.js:111790`: Unnecessary escape character '!'
  - `index.js:111790`: Unnecessary escape character '?'
  - `index.js:111790`: Unnecessary escape character '.'
  - `index.js:111790`: Unnecessary escape character '"'
  - `index.js:111790`: Unnecessary escape character '('
  - `index.js:111790`: Unnecessary escape character ')'
  - `index.js:111790`: Unnecessary escape character '\['
  - `index.js:111790`: Unnecessary escape character '{'
  - `index.js:111790`: Unnecessary escape character '}'
  - `index.js:111790`: Unnecessary escape character '\*'
  - `index.js:111790`: Unnecessary escape character '\\''
  - `index.js:111790`: Unnecessary escape character '&'
  - `index.js:111790`: Unnecessary escape character '%'
  - `index.js:111790`: Unnecessary escape character '\`'
  - `index.js:111790`: Unnecessary escape character '^'
  - `index.js:111790`: Unnecessary escape character '+'
  - `index.js:111790`: Unnecessary escape character '<'
  - `index.js:111790`: Unnecessary escape character '='
  - `index.js:111790`: Unnecessary escape character '>'
  - `index.js:111790`: Unnecessary escape character '|'
  - `index.js:111790`: Unnecessary escape character '~'
  - `index.js:114303`: Unexpected control character
  - `index.js:114527`: Unnecessary escape character '\*'
  - `index.js:114527`: Unnecessary escape character '/'
  - `index.js:114527`: Unnecessary escape character '/'
  - `index.js:114527`: Unnecessary escape character '/'
  - `index.js:114585`: Unnecessary escape character '\*'
  - `index.js:114585`: Unnecessary escape character '/'
  - `index.js:114585`: Unnecessary escape character '/'
  - `index.js:114585`: Unnecessary escape character '/'
  - `index.js:115513`: Expected expression to be used
  - `index.js:115575`: Expected expression to be used
  - `index.js:115576`: Expected expression to be used
  - `index.js:115786`: Expected expression to be used
  - `index.js:115901`: Expected expression to be used
  - `index.js:115994`: Expected expression to be used
  - `index.js:116263`: Catch parameter 'e' is caught but never used.
  - `index.js:116600`: Catch parameter 'e' is caught but never used.
  - `index.js:117668`: Parameter '\_' is declared but never used.
  - `index.js:118012`: Parameter '\_' is declared but never used.
  - `index.js:120122`: Catch parameter 'e' is caught but never used.
  - `index.js:120175`: Catch parameter 'error' is caught but never used.
  - `index.js:120320`: Catch parameter 'error' is caught but never used.
  - `index.js:120335`: Catch parameter 'error' is caught but never used.
  - `index.js:120389`: Expected expression to be used
  - `index.js:132921`: Unnecessary escape character '/'
  - `index.js:132921`: Unnecessary escape character '|'
  - `index.js:133276`: Catch parameter 'error' is caught but never used.
  - `index.js:133639`: Catch parameter 'e' is caught but never used.
  - `index.js:134643`: Expected expression to be used
  - `index.js:134787`: Catch parameter 'e' is caught but never used.
  - `index.js:135590`: Parameter 'errors' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:135745`: 'RAL' is a function.
  - `index.js:136064`: 'RIL' is a function.
  - `index.js:137491`: Parameter '\_' is declared but never used.
  - `index.js:137507`: Parameter '\_' is declared but never used.
  - `index.js:141687`: Catch parameter 'e' is caught but never used.
  - `index.js:142015`: Catch parameter 'e' is caught but never used.
  - `index.js:142044`: Catch parameter 'e' is caught but never used.
  - `index.js:142224`: Catch parameter 'e' is caught but never used.
  - `index.js:142622`: Unnecessary escape character '/'

  </details>

## Similarity

```mermaid
quadrantChart
    title Src
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Src: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Button names, Link names, Form field names, Image names, Custom content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
