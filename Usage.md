# Usage

- [Basic usage](#basic-usage)
- [Min and Max](#min-and-max)
- [Usable built-in methods](#usable-built-in-methods)
- [Event](#event)
- [Themes](#themes)

For Vue, see [Usage (Vue)](https://github.com/dmuy/MDTimePicker/wiki/Usage-(Vue)).

## Basic usage

Include the [stylesheet and script](https://github.com/dmuy/MDTimePicker/wiki/Installation), then initialize the picker.

```html
<input type="text" id="timepicker">
<input type="text" class="mdtimepicker-input">
```

```js
// a selector, an element, or a list of elements (NodeList, HTMLCollection, array)
mdtimepicker('#timepicker')
mdtimepicker(document.getElementById('timepicker'), { is24hour: true })

// no target: every input with the `mdtimepicker-input` class
mdtimepicker()
mdtimepicker({ theme: 'teal' })
```

- The input becomes read-only while the picker is attached. `destroy` restores its original state.
- Clicking the input, or pressing **Enter** on it, opens the picker. **Esc** closes it.
- If the input already has a value, it is parsed using `format` and used as the initial time. Otherwise the current system time is used.
- The value is only committed with **OK** (or **Clear**, if `clearBtn` is on). The input then holds the display value (`format`), and its `data-time` attribute holds the value formatted with `timeFormat`. Clearing removes `data-time`.
- Initializing an input that already has a picker does not create a second one.

All options are listed on the [Options](https://github.com/dmuy/MDTimePicker/wiki/Options) page.

## Min and Max

Restrict the selectable range with `minTime` and `maxTime`, or per input with `data-mintime` and `data-maxtime` (the attribute wins). Values are written in the picker's `format`, or `'now'` for the current system time.

```html
<input type="text" id="work-hours" data-mintime="9:00 AM" data-maxtime="5:00 PM">
```

```js
mdtimepicker('#work-hours')

mdtimepicker('#from-now', { minTime: 'now' })
mdtimepicker('#morning', { is24hour: true, maxTime: '12:00' })
```

Times outside the range are disabled on the clock, and **OK** does nothing while the selected time is out of range. Change or remove a limit later with the methods below:

```js
mdtimepicker('#work-hours', 'setMinTime', '8:00 AM')
mdtimepicker('#work-hours', 'setMaxTime', null) // remove the limit
```

## Usable built-in methods

Call a method with `mdtimepicker(target, method, ...args)`. If the target has no picker yet, one is created first. The exception is `destroy`, which does nothing on an input that was never initialized. An unknown method name throws an error.

| Method | Arguments | Description |
| --- | --- | --- |
| `setValue` | `value: string` | Sets the value and updates the input and `data-time`. Written in `format`. Throws if the time is invalid. Does not fire `timeChanged` or the `change` event. |
| `setMinTime` | `time: string \| null` | Sets the minimum time (in `format`, or `'now'`). `null` removes it. |
| `setMaxTime` | `time: string \| null` | Sets the maximum time (in `format`, or `'now'`). `null` removes it. |
| `setHour` | `hour: number` | Sets the hour of the time being selected in the open picker (0–23). |
| `setMinute` | `minute: number` | Sets the minute of the time being selected (0–59). |
| `setPeriod` | `period: 'am' \| 'pm'` | Sets the period of the time being selected (case-insensitive). |
| `resetSelected` | none | Resets the selection to the committed value. |
| `show` | none | Opens the picker. Does nothing while the input is disabled. |
| `hide` | none | Closes the picker. |
| `destroy` | none | Removes the picker and restores the input. |

```js
mdtimepicker('#timepicker', 'setValue', '1:30 PM')
mdtimepicker('#timepicker', 'show')
mdtimepicker('#timepicker', 'destroy')

// works on lists too
mdtimepicker('.mdtimepicker-input', 'setMaxTime', 'now')
```

`setHour`, `setMinute`, `setPeriod` and `resetSelected` change the picker's working selection, not the input. Use `setValue` to change the input itself.

`mdtimepicker.defaults(options)` sets default options for pickers initialized afterwards. See [Options](https://github.com/dmuy/MDTimePicker/wiki/Options#setting-options).

## Event

Besides the `timeChanged` callback, the input dispatches DOM events when the time changes through **OK** or **Clear**:

- `change`: bubbles.
- `timechanged`: a `CustomEvent` with the data on `event.detail` and on `event.data`.

```js
const input = document.getElementById('timepicker')

input.addEventListener('timechanged', e => {
    console.log(e.detail.time)  // value formatted with `timeFormat`, `null` when cleared
    console.log(e.detail.value) // display value (`format`), '' when cleared
})

// delegated
document.addEventListener('change', e => {
    if (e.target.matches('.mdtimepicker-input')) console.log(e.target.value)
})
```

Callbacks (`ready`, `timeChanged`, `shown`, `hidden`) are described under [Callback Functions](https://github.com/dmuy/MDTimePicker/wiki/Options#callback-functions).

## Themes

Built-in themes: `blue` (default), `red`, `green`, `teal`, `purple` and `indigo`.

```js
mdtimepicker('#timepicker', { theme: 'teal' })
```

```html
<input type="text" class="mdtimepicker-input" data-theme="teal">
```

### Dark mode

Every theme has a dark variant. Turn it on with the `darkMode` option or the `data-dark-mode` attribute (the attribute wins).

```js
mdtimepicker('#a', { theme: 'teal', darkMode: true })
mdtimepicker('#b', { theme: 'teal', darkMode: 'auto' }) // follows the system setting
```

```html
<input class="mdtimepicker-input" data-theme="teal" data-dark-mode>
<input class="mdtimepicker-input" data-theme="teal" data-dark-mode="auto">
<input class="mdtimepicker-input" data-dark-mode="false">
```

> The v2 `dark` theme was replaced by `darkMode`. `theme: 'dark'` still works and gives the default palette in dark mode.

### Custom themes with CSS

The picker's colors are CSS custom properties, so a theme can be written in plain CSS. Any property left out falls back to the default palette.

```css
.mdtp__wrapper[data-theme='brand'] {
    --mdtp-primary: #00639b;              /* hand, selected digit, buttons */
    --mdtp-on-primary: #fff;
    --mdtp-primary-container: #cde5ff;    /* active hour/minute box */
    --mdtp-on-primary-container: #001d32;
    --mdtp-period: #e6f0fa;               /* selected AM/PM */
    --mdtp-on-period: #001d32;
    --mdtp-surface: #eef1f6;              /* dialog */
    --mdtp-surface-highest: #e1e2e8;      /* dial, inactive hour/minute box */
    --mdtp-on-surface: #1a1c1e;
    --mdtp-on-surface-variant: #42474e;
    --mdtp-error: #ba1a1a;                /* Clear button */
}
```

```js
mdtimepicker('#timepicker', { theme: 'brand' })
```

Dark mode adds the `mdtp--dark` class to the wrapper, so a theme's dark variant goes in a `.mdtp__wrapper[data-theme='brand'].mdtp--dark` rule.

### Custom themes with Sass

To derive a theme, light and dark, from a single color, edit `src/themes/_format.scss` in the repository:

```scss
@use 'theme';

// pick a primary dark enough for white text on top of it
@include theme.theme('yellow', #7c5800);

// any token can be overridden too
@include theme.theme('yellow', #7c5800) {
    --mdtp-primary-container: #ffdea6;
}
```

Then build it and include the generated stylesheet after the main one:

```sh
npm run build-theme   # creates dist/mdtimepicker-theme.css and .min.css
```

```html
<link rel="stylesheet" href="dist/mdtimepicker.min.css">
<link rel="stylesheet" href="dist/mdtimepicker-theme.min.css">
```