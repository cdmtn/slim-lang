<div align="center">
  <img width="800" src="https://github.com/user-attachments/assets/29849f19-9e0f-49d0-a188-74714c14b0a4" />
  <h1>Slim</h1>
  <h4 align="center">Slim extends JavaScript with runtime types, structs, operators, and components, compiling to plain Javascript</h4>
</div>

<div align="center">
    <a href="https://codemotion.yurba.one/github">CodeMotion IDE</a>
    ⋅
    <a href="https://codemotion.yurba.one/telegram">Telegram (News on russian)</a>
    ⋅
    <a href="docs/index.md">Documentation</a>
    ⋅
    <a href="docs/01-start.md">Getting started</a>
</div>

<br>

> [!IMPORTANT]
> Slim is still early in development. Please report bugs in Issues and send pull requests for improvements.

Slim builds on JavaScript syntax: it adds keywords (`struct`, `enum`, `type`, `trait`, `component`, `state`, `func`, `use`, `match`...), type annotations and a few operators on top of the language you already know. The compiler also checks your code statically, so some JavaScript that would only fail when it runs (an undeclared name, a call with the wrong arguments) is a compile error in Slim.

## Why Slim?

Slim is for projects where data validation needs to stay in the running program. Types are not erased: typed variables, parameters, return values and structs check the values they receive at runtime, and a static checker reports what it can prove at compile time. Slim compiles to JavaScript and works directly with npm packages. It fits API clients and servers, CLI tools, scripts, UI forms, libraries and embedded JavaScript environments.

| | JavaScript | TypeScript | Slim |
|---|---|---|---|
| Static checks | No | Yes | Yes, where possible |
| Runtime validation | Manual | Manual or libraries | Built in for typed values and structs |
| Data modelling | Objects and classes | Interfaces and types | Structs, enums, defaults, inheritance, validators |
| API and external data | Trust it or validate manually | Types are erased at runtime | Validate at the boundary with a `struct` or `type` |
| Components | Native APIs or a framework | Native APIs or a framework | Reactive components and custom elements, no virtual DOM |
| Tooling | Depends on the project | Depends on the project | Compiler, formatter, test runner, REPL, dev server, web server; package manager `spm` as a separate package |

Slim does not aim to replace TypeScript everywhere. It is useful when runtime guarantees and built-in language tools matter.

## Install

Requirements: Node.js 22.12+ and Git.

```console
npm i -g @slim-lang/core
slmc --version
```

The package manager is a separate package: `npm i -g @slim-lang/spm` (see [spm](docs/04-CLI/02-spm.md)).

Or from source:

```console
git clone https://github.com/cdmtn/slim-lang.git
cd slim-lang
npm i
npm link
```

Create a project (in a folder with a `package.json`) and run it:

```console
slmc init
slmc run
```

See [Installation](docs/02-installation.md) for local installs and project setup.

## A quick look

```js
struct User {
    name: string
    roles: string[]
}

func greet(user: User) -> string {
    return `Hello, ${user.name}!`
}

log(greet({ name: "Ada", roles: ["admin"] }))                  // Hello, Ada!
log(greet(JSON.parse(`{ "name": "John", "roles": [1, 2] }`))) // ❌ TypeError: function "greet": argument<0> "user" expected User, got object
```

```js
component Counter() {
    state count = 0
    return <button onClick=${() => count++}>Clicked ${count} times</button>
}
```

## Contributing

Run the test suite with:

```console
npm test
```
