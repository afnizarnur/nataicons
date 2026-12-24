<div align="center">
  <img src=".github/icon.svg" width="64" alt="">
  <h1>Nataicons</h1>
  <p>120 simple, fun icons in two sizes, for HTML, Vue and React.</p>
  <p><a href="https://www.npmjs.com/package/nataicons">npm</a> · <a href="https://www.npmjs.com/package/@nataicons/vue">Vue</a> · <a href="https://www.npmjs.com/package/@nataicons/react">React</a> · <a href="https://github.com/afnizarnur/nataicons/issues/new/choose">Request an icon</a></p>
  <br>
  <img src=".github/shot.png" width="100%" alt="All the Nataicons in a grid">
</div>

## Install

```bash
npm install nataicons         # SVG files and sprites
npm install @nataicons/vue    # Vue components
npm install @nataicons/react  # React components
```

## Use

### SVG

Copy an icon from `icons/24x24` or `icons/20x20` inside `node_modules/nataicons` into your HTML:

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24">
  <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.5 14l8.515-11v6.5H21L12.015 21v-7H3.5z"/>
</svg>
```

Or put `nataicons-sprite.svg` in your page and point to an icon by size and name:

```html
<svg width="24" height="24">
  <use xlink:href="#24x24--alarm"></use>
</svg>
```

### Vue

```vue
<script>
import { AlarmIcon, NataIcon } from "@nataicons/vue"

export default {
  components: { AlarmIcon, NataIcon }
}
</script>

<template>
  <AlarmIcon color="red" size="24" />
  <NataIcon name="bell" color="blue" size="32" />
</template>
```

### React

```jsx
import { AlarmIcon, NataIcon } from "@nataicons/react"

function MyComponent() {
  return (
    <div>
      <AlarmIcon color="red" size={24} />
      <NataIcon name="bell" color="blue" size={32} />
    </div>
  )
}
```

`size` is in pixels, and `color` takes any CSS color. The icons are drawn for 24px and 20px.

## Develop

```bash
npm install
npm run build
```

This rebuilds the SVGs, the sprites and the Vue and React components.

## Credits

Made with the folks at Natatoko, and inspired by [vue-hero-icons](https://github.com/matschik/vue-hero-icons), [radix-icons](https://github.com/modulz/radix-icons) and [heroicons](https://github.com/tailwindlabs/heroicons).

## License

[MIT](LICENSE) © [Afnizar Nur Ghifari](https://afnizarnur.com). Use the icons in any personal, open-source or commercial work. Credit is optional but appreciated.
