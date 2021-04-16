# Deploy

#### Set API

```bash
code ./.env.production
```

```
REACT_APP_API=https://typescript-crud-api.herokuapp.com
```

#### Add gh-pages

```bash
yarn add gh-pages
```

#### Add deploy scripts

```bash
code ./package.json
```

```js
{
  ...
  "homepage": "/typescript-crud",
  "dependencies": {
    ...
  },
  "scripts": {
    ...,
    "predeploy": "yarn run build",
    "deploy": "gh-pages -d build"
  },
  ...
}
```

#### Commit

```bash
git add .
git commit -m "Deploy"
```

#### Rename local branch to main (if necessary)

```
git branch -m master main
```

#### Push to a GitHub repo

```bash
git remote add origin git@github.com:jp7internet/typescript-crud.git
git push -u origin main
```

#### Deploy to GitHub Pages

```bash
yarn deploy
```

#### Open

```bash
open https://jp7internet.github.io/typescript-crud
```

* Replace "jp7internet" with your GitHub user name.
