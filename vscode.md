# VS Code

## Shortcuts

| Command  | Description                     |
| :------- | :------------------------------ |
| Ctrl + J | opens new Terminal              |
| Ctrl + J | stash tracked + untracked files |

## Settings

Install the following extensions:

- Prettier
- ESLint
- Live Server
- Thunder Client

`settings.json` file:

```
{
  "editor.formatOnSave": true,
  "files.autoSave": "onFocusChange",
  "workbench.colorTheme": "Light 2026",
  "explorer.confirmDelete": false,
  "git.autofetch": true,

  // Prettier
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
  },

  //ESLint
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
  },
}
```
