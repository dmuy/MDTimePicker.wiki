# Options

- [Configurations](#configurations)
  - [Callback Functions](#callback-functions)
- [Setting options](#setting-options)
- [Formatting](#formatting)

## Configurations

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `timeFormat` | `string` | `'hh:mm:ss.000'` | Format of the time value stored in the input's `data-time` attribute. |
| `format` | `string` | `'h:mm tt'` | Format of the value shown in the input. When `is24hour` is `true` and no `format` is given, it defaults to `'hh:mm'`. |
| `theme` | `string` | `'blue'` | Theme of the picker. Built-in: `blue`, `red`, `green`, `teal`, `purple`, `indigo`. Override per input with `data-theme`. |
| `darkMode` | `boolean \| 'auto'` | `false` | Uses the dark variant of the theme. `'auto'` follows the system setting (`prefers-color-scheme`) and switches live when it changes. Override per input with `data-dark-mode`. |
| `hourPadding` | `boolean` | `false` | Zero-pads hour values below 10 in the display value (`h` token). 24-hour formats are always padded. |
| `clearBtn` | `boolean` | `false` | Shows the **Clear** button. |
| `is24hour` | `boolean` | `false` | Uses the 24-hour clock in the picker. |
| `minTime` | `string \| null` | `undefined` | Minimum selectable time, written in `format`, or `'now'`. Override per input with `data-mintime`. |
| `maxTime` | `string \| null` | `undefined` | Maximum selectable time, written in `format`, or `'now'`. Override per input with `data-maxtime`. |
| `events` | `object` | see below | [Callback functions](#callback-functions). |

### Data attributes

These attributes on the input take precedence over the matching option:

| Attribute | Overrides | Example |
| --- | --- | --- |
| `data-theme` | `theme` | `data-theme="teal"` |
| `data-dark-mode` | `darkMode` | `data-dark-mode` or `="true"` turns it on, `="false"` turns it off, `="auto"` follows the system |
| `data-mintime` | `minTime` | `data-mintime="9:00 AM"` |
| `data-maxtime` | `maxTime` | `data-maxtime="5:00 PM"` |

`min` and `max` values are read in `format`, so `"9:00 AM"` matches the default format `h:mm tt`, while a 24-hour picker takes `"09:00"`. See [Min and Max](https://github.com/dmuy/MDTimePicker/wiki/Usage#min-and-max).

### Callback functions

Callbacks go under `events`. Inside each one, `this` and the last argument are the picker instance.

| Callback | Arguments | Description |
| --- | --- | --- |
| `ready` | `(picker)` | Called once the picker is initialized. |
| `timeChanged` | `(data, picker)` | Called when the time is changed with the **OK** or **Clear** button. |
| `shown` | `(picker)` | Called after the picker is shown. |
| `hidden` | `(picker)` | Called after the picker is hidden. |

`data` passed to `timeChanged`:

| Property | Type | Description |
| --- | --- | --- |
| `time` | `string \| null` | The value formatted with `timeFormat`. `null` when the value was cleared. |
| `value` | `string` | The display value formatted with `format`. Empty when cleared. |

```js
mdtimepicker('#timepicker', {
    events: {
        ready(picker) { console.log('ready') },
        timeChanged(data, picker) { console.log(data.time, data.value) },
        shown(picker) { },
        hidden(picker) { }
    }
})
```

The same data is also available through the `timechanged` DOM event on the input. See [Event Handling](https://github.com/dmuy/MDTimePicker/wiki/Usage#event).

## Setting options

**Per call**: pass the options when you initialize:

```js
mdtimepicker('#timepicker', { is24hour: true, clearBtn: true })
```

Without a target, every input with the `mdtimepicker-input` class is initialized:

```js
mdtimepicker({ theme: 'teal' })
```

**Globally**: `mdtimepicker.defaults()` sets the defaults for every picker initialized *after* the call. Each call replaces the previously set defaults, and options passed to `mdtimepicker()` win over them.

```js
mdtimepicker.defaults({ theme: 'teal', clearBtn: true })

mdtimepicker('#a')                  // teal, with Clear button
mdtimepicker('#b', { theme: 'red' }) // red, with Clear button
```

**Per input**: use the [data attributes](#data-attributes) above.

## Formatting

`format` and `timeFormat` accept these tokens. Any other character is kept as it is.

| Token | Output | Example |
| --- | --- | --- |
| `h` | Hour, 12-hour clock (1–12). Zero-padded when `hourPadding` is `true`. | `3`, `12` |
| `hh` | Hour, 24-hour clock (00–23), always zero-padded. | `03`, `15` |
| `mm` | Minutes (00–59). | `05` |
| `ss` | Seconds. The picker has no seconds, so this is always `00`. | `00` |
| `t` | Lowercase period. | `a`, `p`... see note |
| `tt` | Uppercase period (`AM` / `PM`). | `PM` |

> **Note:** `t` outputs the period in lowercase (`am` / `pm`), and `tt` outputs it uppercase (`AM` / `PM`). Using `hh` makes the format a 24-hour format, so `t` and `tt` output nothing.

| Format | Result (3:05 PM) |
| --- | --- |
| `h:mm tt` (default) | `3:05 PM` |
| `h:mm t` | `3:05 pm` |
| `hh:mm tt` | `15:05` |
| `hh:mm` | `15:05` |
| `hh:mm:ss.000` (default `timeFormat`) | `15:05:00.000` |

With `hourPadding: true`, `h:mm tt` gives `03:05 PM`.