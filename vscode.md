# VS Code

## Shortcuts

| Command          | Description        |
| :--------------- | :----------------- |
| Ctrl + J         | opens new Terminal |
| Ctrl + Shift + P | command pallete    |

Add snippets: open command pallete, type `snippets`.

## Settings

Install the following extensions:

- Prettier
- ESLint
- Live Server
- Thunder Client
- [Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)

`settings.json` file:

```
{
  "editor.formatOnSave": true,
  "files.autoSave": "onFocusChange",
  "explorer.confirmDelete": false,
  "git.autofetch": true,
  "git.enableSmartCommit": true,

  // Prettier
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
  },

  // ESLint
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
  },
}
```
