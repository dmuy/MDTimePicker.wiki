# NPM
Install via npm:
```
npm i @dmuy/timepicker
```

Include in your app
```javascript
import '@dmuy/timepicker/dist/mdtimepicker.css'
import mdtimepicker from '@dmuy/timepicker'
```

[Older version (with jQuery dependency)](https://www.npmjs.com/package/@dmuy/jquery-timepicker)

# CDN
Use the following if you don't want to host the `js` and `css` files:
### [UNPKG](https://unpkg.com/)
```
https://unpkg.com/@dmuy/timepicker@{version}/dist/mdtimepicker.css
https://unpkg.com/@dmuy/timepicker@{version}/dist/mdtimepicker.js
```
### [jsDelivr](https://www.jsdelivr.com/features#gh)
```
https://cdn.jsdelivr.net/gh/dmuy/MDTimePicker@{version}/dist/mdtimepicker.css
https://cdn.jsdelivr.net/gh/dmuy/MDTimePicker@{version}/dist/mdtimepicker.js
```
For production, use the minified version by adding `.min` to the file name (i.e. `mdtimepicker.min.js`)

***Note: Replace `{version}` with the version you want to use.***

# Self Hosting
Copy `mdtimepicker.css` and `mdtimepicker.js` (or the minified versions `*.min.js` and `*.min.css`) in the `dist` folder and include in your app:
```html
<link rel="stylesheet" type="text/css" href="{path-to}/mdtimepicker.css">
<script type="text/javascript" src="{path-to}/mdtimepicker.js"></script>
```
***Note: Replace `{path-to}` with the absolute or relative path to where you copied the css and js files.***