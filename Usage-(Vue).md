# Usage (Vue)

- [Install](#install)
- [Vue 3](#vue-3)
- [Vue 2](#vue-2)
- [Component](#component)
- [Directive](#directive)
- [Events](#events)
- [Component methods](#component-methods)
- [Nuxt](#nuxt)

MDTimePicker ships a plugin for Vue 2 and one for Vue 3. Each registers a `<mdtimepicker>` component and a `v-mdtimepicker` directive. Vue is an optional peer dependency (`^2.6.0 || ^3.0.0`). See [Installation](https://github.com/dmuy/MDTimePicker/wiki/Installation) for the package itself.

The plugin entry points import the stylesheet for you, so you don't need to import the CSS.

## Install

```sh
npm install @dmuy/timepicker
```

## Vue 3

```js
import { createApp } from 'vue'
import MdTimePickerPlugin from '@dmuy/timepicker/vue3-timepicker'
import App from './App.vue'

createApp(App).use(MdTimePickerPlugin).mount('#app')
```

Options passed to `use()` become the global defaults, the same as `mdtimepicker.defaults()`:

```js
createApp(App).use(MdTimePickerPlugin, { theme: 'teal', clearBtn: true }).mount('#app')
```

### Local registration

The component and directive are also exported by name, if you don't want to register them globally:

```vue
<script setup>
import { MdTimePicker, vMdTimePicker } from '@dmuy/timepicker/vue3-timepicker'
</script>

<template>
    <MdTimePicker :options="{ is24hour: true }" />
    <input v-md-time-picker="{ is24hour: true }">
</template>
```

## Vue 2

```js
import Vue from 'vue'
import MdTimePickerPlugin from '@dmuy/timepicker/vue-timepicker'

Vue.use(MdTimePickerPlugin)
// with global defaults
Vue.use(MdTimePickerPlugin, { theme: 'teal' })
```

## Component

`<mdtimepicker>` renders a text input and attaches a picker to it.

```vue
<template>
    <mdtimepicker :options="options" @timechanged="onChanged" />
</template>

<script>
export default {
    data() {
        return {
            options: { is24hour: true, clearBtn: true }
        }
    },
    methods: {
        onChanged(e) {
            console.log(e.detail.time, e.detail.value)
        }
    }
}
</script>
```

### Props

| Prop | Type | Description |
| --- | --- | --- |
| `options` | `object` | [Options](https://github.com/dmuy/MDTimePicker/wiki/Options#configurations) of the picker. |
| `ready` | `function` | `ready` callback. |
| `time-changed` | `function` | `timeChanged` callback. |
| `shown` | `function` | `shown` callback. |
| `hidden` | `function` | `hidden` callback. |

The callback props and `options.events` are merged. If both set the same callback, the prop wins.

```vue
<mdtimepicker
    :options="{ events: { shown: () => console.log('shown') } }"
    :time-changed="(data, picker) => console.log(data.time, data.value)" />
```

> `options` is read once, when the component is mounted. Changing it afterwards has no effect, so use the [component methods](#component-methods) to change the value or the min and max at runtime.

The component has no `v-model`. To keep a value in your state, listen to `timechanged` (or `time-changed`) and store the result. To set a value from your state, call `setValue` on the component ref.

## Directive

`v-mdtimepicker` attaches a picker to any `<input>`. Pass the options as the binding value.

```vue
<input v-mdtimepicker="{ is24hour: true }">
<input v-mdtimepicker>
<input v-mdtimepicker="{ theme: 'teal', darkMode: 'auto' }" data-mintime="9:00 AM">
```

The binding value is read once, on mount, and the picker is destroyed when the element unmounts. [Data attributes](https://github.com/dmuy/MDTimePicker/wiki/Options#data-attributes) (`data-theme`, `data-dark-mode`, `data-mintime`, `data-maxtime`) work as usual.

## Events

`timechanged` is the DOM `CustomEvent` dispatched by the input, with the data on `event.detail`:

```vue
<mdtimepicker @timechanged="e => console.log(e.detail.time, e.detail.value)" />
```

| Property | Description |
| --- | --- |
| `detail.time` | Value formatted with `timeFormat`; `null` when cleared. |
| `detail.value` | Display value formatted with `format`; empty when cleared. |

On the directive, use a normal listener: `<input v-mdtimepicker @timechanged="onChanged">`. In Vue 3 this works on a native element as `@timechanged`.

## Component methods

Call these through a template ref:

| Method | Arguments | Description |
| --- | --- | --- |
| `setValue` | `value: string` | Sets the value, written in `format`. |
| `setMinTime` | `time: string \| null` | Sets the minimum time. `null` removes it. |
| `setMaxTime` | `time: string \| null` | Sets the maximum time. `null` removes it. |
| `show` | none | Opens the picker. |
| `hide` | none | Closes the picker. |
| `destroy` | none | Removes the picker. Called automatically on unmount. |

```vue
<template>
    <mdtimepicker ref="picker" :options="{ minTime: '9:00 AM' }" />
    <button @click="$refs.picker.setValue('1:30 PM')">Set 1:30 PM</button>
    <button @click="$refs.picker.show()">Open</button>
</template>
```

In Vue 3 with `<script setup>`, use `const picker = ref(null)` and `picker.value.setValue('1:30 PM')`.

For the other methods (`setHour`, `setMinute`, `setPeriod`, `resetSelected`), or for a list of inputs, use the plain function on the input element. See [Built-in Methods](https://github.com/dmuy/MDTimePicker/wiki/Usage#usable-built-in-methods).

## Nuxt

The picker touches `document`, so it must only run in the browser. Register the plugin from a client-only Nuxt plugin.

**Nuxt 3**: `plugins/mdtimepicker.client.ts`

```ts
import MdTimePickerPlugin from '@dmuy/timepicker/vue3-timepicker'

export default defineNuxtPlugin(nuxtApp => {
    nuxtApp.vueApp.use(MdTimePickerPlugin)
})
```

If the stylesheet import fails during the build, add the package to the build transpile list in `nuxt.config.ts`:

```ts
export default defineNuxtConfig({
    build: { transpile: ['@dmuy/timepicker'] }
})
```

**Nuxt 2**: `plugins/mdtimepicker.js`

```js
import Vue from 'vue'
import MdTimePickerPlugin from '@dmuy/timepicker/vue-timepicker'

Vue.use(MdTimePickerPlugin)
```

```js
// nuxt.config.js
export default {
    plugins: [{ src: '~/plugins/mdtimepicker.js', mode: 'client' }],
    build: { transpile: ['@dmuy/timepicker'] }
}
```

If the picker still renders during SSR, wrap it in `<client-only>` (Nuxt 2) or `<ClientOnly>` (Nuxt 3).