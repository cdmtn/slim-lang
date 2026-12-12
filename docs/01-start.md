# Getting started

The first steps with Slim. What it is and what it is for: see the [README](../README.md).

## A first look

A typed parameter checks data from outside where it enters your code:

```js
func total(prices: float[]) -> float {
    return prices.reduce((sum, p) => sum + p, 0)
}

log(total([1.5, 2]))                     // 3.5
total(JSON.parse(`[9.99, "5"]`))         // ❌ TypeError: function "total": argument<0> "prices" expected float[], got array
```

What can be proven before the program runs is reported at compile time, and no compiled file is written:

```js
struct User {
    name: string
    age: int
}

const u: User = { name: "Ada", age: "old" } // ❌ "User.age" expects int, got string
```

```text
TypeError: "User.age" expects int, got string
    at index.slim:6:37

  const u: User = { name: "Ada", age: "old" }
                                      ^
```

## Main commands

| Command | What it does |
|---|---|
| `slmc init` | Create `slimconfig.json` and a starter `index.slim` |
| `slmc build` | Compile the project into `slim-dist/` (`--release`, `--no-check`, `--force`) |
| `slmc run` | Build and run the project |
| `slmc server --dev` | Run the Slim server with watch, rebuild and live reload |
| `slmc test` | Run `*.test.slim` files (`--filter`, `--coverage`) |
| `slmc fmt` | Format Slim source |
| `slmc repl` | Interactive REPL |
| `spm i <name>` | Install a package (`@slim-lang/spm`) |

All commands and options: [slmc](04-CLI/01-slmc.md), [spm](04-CLI/02-spm.md).

## Next steps

- [Install Slim](02-installation.md) and create a project
- Read about [types](03-types/01-about-types.md) and [structures](07-structures/01-creating.md)
- Build a UI with [components](08-components/01-creating.md) and [reactivity](10-reactivity/index.md)

Next: [Installation](02-installation.md).
