# LearnPlaywright

A comprehensive hands-on curriculum for learning JavaScript and Playwright, organized into 32 progressive chapters. Starts from absolute basics (Node.js setup, variables, loops) and builds up to Playwright test automation with TypeScript, OOP, and CI integration.

## Chapters

### JavaScript Fundamentals (Ch 1–10)

| # | Chapter | Topics |
|:-:|---------|--------|
| 1 | [Basics](chapter_01_basics/README.md) | Node.js setup, `console.log`, variables, JIT / hot code |
| 2 | [Javascript Concepts](chapter_02_Javascript_Concepts/README.md) | V8 engine, REPL, execution context, hoisting |
| 3 | [Identifier & Literals](chapter_03_Identifier_Literals/README.md) | Identifiers, literals vs variables, `var` vs `let` vs `const` |
| 4 | [Javascript Concepts](chapter_04_Javascript_Concepts/README.md) | Scoping, closure, shadowing, TDZ |
| 5 | [Literal](chapter_05_Literal/README.md) | String, number, boolean, regex literals |
| 6 | [Operator](chapter_06_Operator/README.md) | Arithmetic, comparison, logical, ternary, typeof |
| 7 | [If-Else](chapter_07_If_else/README.md) | Conditional branching, nested if, else-if ladder |
| 8 | [Switch Statement](chapter_08_Switch_Statement/README.md) | Switch-case, fall-through, grouping cases |
| 9 | [User Input](chapter_09_UserInput/README.md) | `readline`, `prompt` equivalents in Node |
| 10 | [Loops](chapter_10_Loops/README.md) | `for`, `while`, `do-while`, `continue`, IQ traps |

### Intermediate JS (Ch 11–18)

| # | Chapter | Topics |
|:-:|---------|--------|
| 11 | [Arrays](chapter_11_Arrays/) | Array methods — push, pop, splice, slice, concat, searching, iteration, transform |
| 12 | [Functions](chapter_12_Funtions/) | Function declarations, expressions, arrow functions, IIFE, callbacks |
| 13 | [Strings](chapter_13_Strings/) | String methods — split, replace, substring, trim, includes, regex |
| 14 | [Objects](chapter_14_Objects/) | Object literal, dot/bracket notation, `this`, spread, destructuring |
| 15 | [2D Arrays](chapter_15_2D_Array/) | Nested arrays, matrix operations, iteration patterns |
| 16 | [Callback](chapter_16_Callback/) | Callback pattern, higher-order functions, array callback methods |
| 17 | [Promise](chapter_17_Promise/) | Promise states, chaining, error handling, `Promise.all`/`race` |
| 18 | [Async Await](chapter_18_Async_Await/) | `async`/`await`, error handling with try/catch, async patterns |

### Playwright Basics (Ch 19–20)

| # | Chapter | Topics |
|:-:|---------|--------|
| 19 | [Playwright Basics](chapter_19_Playwright_Basics/) | Playwright setup, locators, actions, assertions on real app |
| 20 | [Export Import](chapter_20_Export_Import/) | ES modules, `import`/`export`, named vs default exports |

### OOP in JavaScript (Ch 21–25)

| # | Chapter | Topics |
|:-:|---------|--------|
| 21 | [Classes & Objects](chapter_21_Classes_and_Objects/README.md) | `class` syntax, constructor, methods, `new` keyword |
| 22 | [Encapsulation](chapter_22_Encapsulation/README.md) | Private fields (`#`), getters/setters, data hiding |
| 23 | [Inheritance](chapter_23_Inheritance/README.md) | `extends`, `super`, method overriding, prototype chain |
| 24 | [Polymorphism](chapter_24_Polymorphism/README.md) | Many forms — same method, different behaviour |
| 25 | [OOP Interview Questions](chapter_25_OOP_Interview_Questions/README.md) | Common OOP Q&A patterns for SDET interviews |

### TypeScript (Ch 26–31)

| # | Chapter | Topics |
|:-:|---------|--------|
| 26 | [Typescript](chapter_26_Typescript/) | Type annotations, interfaces, basic types, TS config |
| 27 | [TypeScript Interface](chapter_27_TypeScript_Interface/) | Interface definition, optional props, `extends`, `implements` |
| 28 | [ENUM](chapter_28_ENUM/) | Numeric and string enums, const enums, use cases |
| 29 | [Typescript Generic](chapter_29_Typescript_Generic/) | Generic functions, classes, constraints, utility types |
| 30 | [Private Public Protected](chapter_30_PRIVATE_PUBLIC_PROTECTED/) | Access modifiers in TypeScript |
| 31 | [Type Override Decorators](chapter_31_Type_Overide_Decortors/) | Method overriding, decorators in TS |

### Playwright Automation (Ch 32)

| # | Chapter | Topics |
|:-:|---------|--------|
| 32 | [Playwright Fundamentals](chapter_32_Playwright_Fundamentals/) | Test structure, locators, assertions, Page Object Model, CI |

## How to use

```bash
# Clone the repo
git clone https://github.com/girisukumar86/LearnPlaywright.git
cd LearnPlaywright

# Run any JS file (Ch 1–18, 21–25)
node chapter_10_Loops/71_For_loop.js

# Run Playwright tests (Ch 19, 32)
npx playwright test
```

## Requirements

- [Node.js](https://nodejs.org/) v18+
- npm (ships with Node.js)

## CI

Playwright tests run via GitHub Actions on push — see [.github/workflows/playwright.yml](.github/workflows/playwright.yml).

## Author

**Giridhara Prasad S**
