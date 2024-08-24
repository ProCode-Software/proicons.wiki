# HTML ProIcons API
ProIcons are designed to be easy to use inside of HTML. Similar to [Feather Icons](https://github.com/feathericons/feather), ProIcons can be inserted through elements with a `proicon` attribute. To insert an `Add` inside HTML:
```html
<i proicon="add"></icon>
```
Before you can use this functionality, you will need to install the ProIcons API as shown below.

## Setup
### Method 1: Use a CDN provider
The easiest way to install ProIcons is via a CDN provider such as [UNPKG](https://unpkg.com)
```html
<script src="https://unpkg.com/proicons"></script>
```
### Method 2: Install locally
If you want to use ProIcons locally, you can also install ProIcons via NPM.
```
npm install proicons
```
Then you can import ProIcons inside your HTML file:
```html
<script src="path/to/proicons/dist/proicons.js"
```
Replace `path/to/` with the actual path to your `node_modules` folder (relative to the HTML file).