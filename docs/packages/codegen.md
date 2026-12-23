# shiki-codegen

<Badges name="shiki-codegen" />

Codegen for Shiki to create optimized bundles dedicated for your usage.

## Usage

### CLI

```bash
npx shiki-codegen \
  --langs typescript,javascript,vue \
  --themes light-plus,dark-plus \
  --engine javascript \
  ./shiki.bundle.ts
```

File `shiki.bundle.ts` will be created with the code that you can use in your project.

::: warning pnpm users
The generated file imports `@shikijs/*` packages directly. By default, pnpm only lets you import packages listed in your `package.json`, so install them explicitly:

```bash
pnpm add \
  @shikijs/core \
  @shikijs/langs \
  @shikijs/themes \
  @shikijs/engine-javascript \
  @shikijs/types
```

- For `--engine oniguruma`, install `@shikijs/engine-oniguruma` and `shiki` instead of `@shikijs/engine-javascript`.
- For `--precompiled`, install `@shikijs/langs-precompiled` instead of `@shikijs/langs`.

:::

Then you can use it in your project:

```ts
import { codeToHtml } from './shiki.bundle'

const html = await codeToHtml(code, { lang: 'typescript', theme: 'light-plus' })
```

### Programmatic

You can also use `shiki-codegen` programmatically, and write the generated code to a file:

```ts
import { codegen } from 'shiki-codegen'

const { code } = await codegen({
  langs: ['typescript', 'javascript', 'vue'],
  themes: ['light-plus', 'dark-plus'],
  engine: 'javascript',
  typescript: true
})

// Write the code to a file
```
