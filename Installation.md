MDTimePicker (`@dmuy/timepicker`) is a Material 3 inspired time picker for input elements. It is written in TypeScript and ships its own type definitions. Vue is optional.

- [Package manager](#package-manager)
- [CDN](#cdn)
- [Manual download](#manual-download)
- [Include in your page](#include-in-your-page)
- [Module bundlers (ES modules)](#module-bundlers-es-modules)
- [CommonJS](#commonjs)
- [TypeScript](#typescript)
- [Vue](#vue)
- [Available files](#available-files)
- [Upgrading from v2](#upgrading-from-v2)

## Package manager

```sh
npm install @dmuy/timepicker
```

```sh
yarn add @dmuy/timepicker
```

```sh
pnpm add @dmuy/timepicker
```

## CDN

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@dmuy/timepicker/dist/mdtimepicker.min.css">
<script src="https://cdn.jsdelivr.net/npm/@dmuy/timepicker/dist/mdtimepicker.min.js"></script>
```

The same files are on unpkg: `https://unpkg.com/@dmuy/timepicker/dist/`. To pin a version, add it after the package name, e.g. `@dmuy/timepicker@3.0.0`.

## Manual download

Download the package from the [releases page](https://github.com/dmuy/MDTimePicker/releases) or copy these files from `dist/`:

- `mdtimepicker.min.js`
- `mdtimepicker.min.css`

## Include in your page

Add the stylesheet and the script, then initialize the picker on an input.

```html
<link rel="stylesheet" href="path/to/mdtimepicker.min.css">

<input type="text" id="timepicker">

<script src="path/to/mdtimepicker.min.js"></script>
<script>
    mdtimepicker('#timepicker', { is24hour: true });
</script>
```

The script exposes a single global function, `mdtimepicker`. You can also skip the JavaScript and use the input's class and data attributes:

```html
<input type="text" class="mdtimepicker-input" data-theme="teal" data-dark-mode="auto">
```

> **Internet Explorer is no longer supported** as of v3.

## Module bundlers (ES modules)

Use this with Vite, webpack, Rollup, Parcel and similar tools.

```js
import mdtimepicker from '@dmuy/timepicker'
import '@dmuy/timepicker/dist/mdtimepicker.css'

mdtimepicker('#timepicker', { is24hour: true })
```

## CommonJS

```js
const mdtimepicker = require('@dmuy/timepicker')
require('@dmuy/timepicker/dist/mdtimepicker.css') // if your bundler handles CSS

mdtimepicker('#timepicker')
```

The CommonJS and UMD builds return the `mdtimepicker` function itself, as in v2.

## TypeScript

No `@types` package is needed.

```ts
import mdtimepicker, { type TimePickerOptions } from '@dmuy/timepicker'
import '@dmuy/timepicker/dist/mdtimepicker.css'

const options: TimePickerOptions = {
    is24hour: true,
    events: {
        timeChanged(data) { console.log(data.time, data.value) }
    }
}

mdtimepicker('#timepicker', options)
mdtimepicker('#timepicker', 'setValue', '13:30')
```

## Vue

Vue is an optional peer dependency (`^2.6.0 || ^3.0.0`). The Vue entry points import the stylesheet for you, so you don't need to import the CSS yourself.

### Vue 3

```js
import { createApp } from 'vue'
import MdTimePickerPlugin from '@dmuy/timepicker/vue3-timepicker'
import App from './App.vue'

createApp(App).use(MdTimePickerPlugin).mount('#app')
```

The `MdTimePicker` component and the `vMdTimePicker` directive are also exported for local registration:

```js
import { MdTimePicker, vMdTimePicker } from '@dmuy/timepicker/vue3-timepicker'
```

### Vue 2

```js
import Vue from 'vue'
import MdTimePickerPlugin from '@dmuy/timepicker/vue-timepicker'

Vue.use(MdTimePickerPlugin)
```

For component usage and Nuxt, see [Usage (Vue)](https://github.com/dmuy/MDTimePicker/wiki/Usage-(Vue)).

## Available files

| Build | File |
| --- | --- |
| ES module (bundlers, `import`) | `dist/mdtimepicker.mjs` |
| UMD (`<script>`, `require()`) | `dist/mdtimepicker.js`, `dist/mdtimepicker.min.js` |
| Stylesheet | `dist/mdtimepicker.css`, `dist/mdtimepicker.min.css` |
| Custom theme stylesheet | `dist/mdtimepicker-theme.css`, `dist/mdtimepicker-theme.min.css` |
| Type definitions | `dist/types/mdtimepicker.d.ts` (ESM), `dist/mdtimepicker.d.cts` (CJS) |
| Vue 2 plugin | `@dmuy/timepicker/vue-timepicker` |
| Vue 3 plugin | `@dmuy/timepicker/vue3-timepicker` |

`mdtimepicker-theme.css` is only needed if you generate a custom theme from `src/themes/_format.scss` (`npm run build-theme`). See [Themes](https://github.com/dmuy/MDTimePicker/wiki/Usage#themes).

## Upgrading from v2

Before moving an existing install to v3, note these changes:

- The `timechanged` event replaces `datechanged`, with the data on `event.detail` and `event.data`. `change` now bubbles, and `onchange` is no longer dispatched.
- The `dark` theme is replaced by the `darkMode` option, which works with any theme.
- Custom theme CSS written for v2 must be rewritten with the `--mdtp-*` custom properties.
- Calling an unknown method name now throws.
- Internet Explorer is no longer supported.

The full list is in the [README](https://github.com/dmuy/MDTimePicker#upgrading-from-v2).