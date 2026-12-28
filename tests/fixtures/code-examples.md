---
title: Code group browser tests
published: 1970-01-03
slug: code-examples
comment: false
---

::: code-group labels=[code.js, code.py, code.html]

```js
console.log("Hello")
```

```py
print("Hello")
```

```html
<p>Hello</p>
```

:::

::: code-group labels=[Dev, Build]

```sh
pnpm dev
```

```sh
pnpm build
```

:::

:::: code-group label="Installation choices"

::: code-tab label="npm"

Install dependencies first.

```sh
npm install
npm run dev
```

Leave the terminal open.

:::

::: code-tab label="pnpm"

```sh
pnpm install
pnpm dev
```

- Install Node.js.
- Use the pinned pnpm version.

:::

::::

::: code-group

```sh [:package: npm]
npm install rehype-code-group
```

```sh [:package: pnpm]
pnpm add rehype-code-group
```

:::

```sh npm2yarn
npm install rehype-code-group
```

:::: code-group label="Install dependencies" sync="firefly-package-manager" persist="local"

::: code-tab label="npm" value="npm"

```sh
npm install
```

:::

::: code-tab label="pnpm" value="pnpm"

```sh
pnpm install
```

:::

::::

:::: code-group label="Start development server" sync="firefly-package-manager" persist="local" orientation="vertical"

::: code-tab label="npm" value="npm"

```sh
npm run dev
```

:::

::: code-tab label="pnpm" value="pnpm"

```sh
pnpm dev
```

:::

::::
