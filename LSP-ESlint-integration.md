## Installation 

1. Download the latest version of VScode ESlint from VScode marketplace and unzip it(alternatively, clone and build https://github.com/Microsoft/vscode-eslint). Make sure that `lsp-eslint-server-command` points to the correct location.

``` elisp

(setq lsp-eslint-server-command 
   '("node" 
     "/home/USER/.vscode/extensions/dbaeumer.vscode-eslint-2.0.11/server/out/eslintServer.js" 
     "--stdio"))

```

2. Install `eslint` either locally globally via:

``` bash
npm install -g eslint
```

3. Invoke `M-x lsp` in html, js, ts buffers.
4. Enjoy