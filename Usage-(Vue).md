## Script
In your `app.js`
```javascript
import Vue from 'vue'
import vueTimePicker from '@dmuy/timepicker/vue-timepicker'

// default
Vue.use(vueTimePicker)

// Or add some global options
Vue.use(vueTimePicker, { theme: 'dark', is24hour: true })
```

### Nuxt
In the `plugins` folder, create `mdtimepicker.js` and paste the script above (only use one line of `Vue.use()`)

In `nuxt.config.js`
```javascript
export default {
  plugins: [
    '@/plugins/mdtimepicker.js'
  ]
}
```

## Markup

### Component
Use as a component (custom element)
```html
<!-- default -->
<mdtimepicker />

<!-- with options -->
<mdtimepicker :options="{ is24hour: true, hourPadding: true }" data-theme="red" data-mintime="now" />
```


### Directive
Use as directive
```html
<!-- default -->
<input type="text" v-mdtimepicker />

<!-- with options -->
<input type="text" v-mdtimepicker="{ is24hour: true, hourPadding: true }" data-theme="red" data-mintime="now" />
```