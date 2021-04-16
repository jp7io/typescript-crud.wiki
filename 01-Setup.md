# Setup

#### Create new React app with TypeScript

```bash
npx create-react-app typescript-crud --template typescript
```

#### Enter into the app directory

```bash
cd typescript-crud
```

#### Remove unnecessary files

```bash
rm ./src/App.css
#rm ./src/App.test.tsx
#rm ./src/reportWebVitals.ts
```

#### Create directories

```bash
mkdir ./src/components
mkdir ./src/contexts
mkdir ./src/hooks
mkdir ./src/interfaces
mkdir ./src/pages
```

#### Add axios

```bash
yarn add axios @types/axios class-validator
```

#### Cleanup index.html

```bash
code ./public/index.html
```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="%PUBLIC_URL%/favicon.ico" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta
      name="description"
      content="A guide to build a TypeScript CRUD"
    />
    <title>TypeScript CRUD</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
  </body>
</html>
```

#### Cleanup App.tsx

```bash
code ./src/App.tsx
```

```tsx
const App: React.FC = () => {
  return (
    <div className="App">
      <header>
        <h1>
          <div className="title">TypeScript CRUD</div>
          <div className="subtitle">With React and TypeORM</div>
        </h1>
      </header>
    </div>
  );
};

export default App;
```

#### Start React app

```bash
yarn start
```

#### Commit

```bash
git add .
git commit -m "Setup"
```

#### Next step: [Styles](02-Styles)
