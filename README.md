# Glory-modal
<p>
  <a href="https://www.npmjs.com/package/glory-modal"><img src="https://img.shields.io/npm/v/glory-modal.svg"></a>
  <a href="https://www.npmjs.com/package/glory-modal"><img src="https://img.shields.io/npm/l/glory-modal.svg"></a>
  <a href="https://www.npmjs.com/package/glory-modal"><img src="https://img.shields.io/npm/dt/glory-modal.svg"></a>
</p>
Modal dialog plugin with multimodals support inspired by <a href="https://getbootstrap.com/">Bootstrap</a> modal dialogs and written in pure JavaScript.

## Demo
[Demo](https://k-ivan.github.io/glory-modal/)

## Installation

### NPM
```sh
npm i glory-modal
```

or CDN (do not forget to replace `{version}` with the current version)
```
https://unpkg.com/glory-modal@latest/dist/gmodal.css
https://unpkg.com/glory-modal@latest/dist/gmodal.js
```
or basic <a href="https://github.com/k-ivan/glory-modal/archive/master.zip">download</a>

## Use
Include the plugin styles
```html
<link rel="stylesheet" href="gmodal.css">
```
Or If you use SASS, you can import a sass source
```scss
@import './node_modules/glory-modal/src/scss/gmodal.scss';
```
We will need a modal window markup
```html
<div class="gmodal" id="exampleModal" role="dialog" aria-labelledby="Modal">
  <div class="gmodal__container">
    <div class="gmodal__dialog">
      <div class="gmodal__header">
        <div class="gmodal__title">Modal</div>
        <button type="button" class="gmodal__close" data-gmodal="dismiss">
            <svg width="24" height="24" viewBox="0 0 24 24" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6.34 6.34l11.32 11.32m-11.32 0L17.66 6.34"/>
          </svg>
        </button>
      </div>
      <div class="gmodal__body">
        Some content
      </div>
      <div class="gmodal__footer">
        <button data-gmodal="dismiss">Close</button>
      </div>
    </div>
  </div>
</div>
```
Add the plugin to the page
```html
<script src="gmodal.js"></script>
```
or if you are using a module bundler
```js
import Gmodal from 'glory-modal';
```

Init plugin
```js
var modal = new Gmodal('#exampleModal');
```

## Options
But we can also use advanced plugin options. Available options and their default values.
```js
new Gmodal(elem, {
  stickySelectors: [],
  animation: true,
  backdrop: true,
  closeBackdrop: true,
  keyboard: true,
  scrollbarGutter: false
});
```
`elem` (string | HTMLElement)
  selector or element

`stickySelectors` (array of strings)
  array with selectors (fixed elements will also be margin-right)

`animation` (bool)
  modal animation

`backdrop` (bool)
  add backdrop

`closeBackdrop` (bool)
  close by clicking on the backdrop, only if the `backdrop: true`

`keyboard` (bool)
  Keyboard events

`scrollbarGutter` (bool)
  Disable the safe padding (padding-right on the body and margin-right on sticky elements) when the modal opens. Turn it on with `scrollbarGutter: true` if you handle the jumping content yourself, for example with `scrollbar-gutter: stable` — otherwise the plugin padding will cause jumps on top of the reserved gutter.

## Public methods
Public methods for working with the plugin

### `.open()`
This method open modal dialog

### `.close()`
This method close modal dialog.

### `.destroy()`
This method stops the plugin. To reinitialize, you need to call the constructor again.

## Static properties and methods

### `Gmodal.closeAll()`
Method will be useful when several modals are open and you need to close all at once

### `Gmodal.modals`
Array with data about open modals

## Events
Plugin provides an event for open|close modal
```js
var elem = document.querySelector('#modal');
var modal = new Gmodal(elem);

elem.addEventListener('gmodal:beforeopen', function(evt) {
  console.log(evt)
})
elem.addEventListener('gmodal:open', function(evt) {
  console.log(evt)
})
elem.addEventListener('gmodal:beforeclose', function(evt) {
  console.log(evt)
})
elem.addEventListener('gmodal:close', function(evt) {
  console.log(evt)
})
```
