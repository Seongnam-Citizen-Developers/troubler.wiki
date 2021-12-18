## requirement

* node 16+
* npm 7+
* vscode

## vite + vue + ts

* vue 3.2+
* vite 2.7+

`npm init vite@latest troubler -- --template vue-ts`

## volar

install vscode extension "Volar"

## prettier

`npm install --save-dev --save-exact prettier`

`echo {}> .prettierrc.json`

```json
// .prettierrc.json

{
  "trailingComma": "es5",
  "tabWidth": 2,
  "semi": false,
  "singleQuote": true
}
```

`echo "" > .prettierignore`

```.gitignore
// .prettierignore

dist
node_modules
```

`npx prettier --write .`

`echo "" > ./.vscode/settings.json`

```json
// .vscode/settings.json

{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

## eslint

wip

## vue-router

wip

## tailwindcss

wip