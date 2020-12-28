# Instalación

📖 Fuentes

[Documentacion oficial](https://tailwindcss.com/docs/installation#installing-tailwind-css-as-a-post-css-plugin) | [Laimoon](https://www.youtube.com/watch?v=4OM26EUodFE&t=26s)

Install dependencias

```sh
$ yarn init -y
$ yarn add tailwindcss@latest postcss@latest autoprefixer@latest
```

create a `postcss.config.js` file in root path and add:

```js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  }
}
```

create file config tailwind with
```sh
$ npx tailwindcss init
```

create a file `src/css/styles.css` and add

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

install postcss-cli

```sh
$ yarn add -D postcss-cli
```
add to package.json

```json
"scripts": {
    "dev": "postcss src/css/styles.css -o public/css/compiled.css"
  },
```

run `yarn dev`

in public create index.htm and link with css build
```html
<head>
    <link rel="stylesheet" href="css/compiled.css" />
</head>
```
