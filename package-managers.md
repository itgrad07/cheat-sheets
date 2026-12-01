# Package namagers

## NPM

Initialize npm project in a folder (creates `package.json` with scripts and deps / devDeps sections):

```
npm init
```

or initialize it with default settings:

```
npm init -y
```

`devDependencies` - deps for development only (linters, tests, types etc.)

`dependencies` - deps for development and production


Installing **dependencies**:

```
npm i express
```

```
npm install express@4.13.4 --save
```

Installing **devDependencies**:

```
npm i jest -D
```

```
npm install express@4.13.4 --save-dev
```

`npm start` or `npm run start` to start a application

## Create-react-app

Creates React + Typescript project:

```
npx create-react-app . --template typescript
```

or

```
npx create-react-app app-name --template typescript
```

Application opens on [https://localhost:3000](https://localhost:3000)

## Yarn



## Vite

To create a project in existing folder:

```
npm create vite@latest .
```

To create a project and assign project a name `app-name`:

```
npm create vite@latest app-name
```

Then `cd app-name` and install packages `npm i`

Run the project:

```
npm run dev
```

