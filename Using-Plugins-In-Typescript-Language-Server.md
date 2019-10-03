You could use `tsserver` plugins when using typescript language server. Here it is example code:



``` elisp
(setq lsp-clients-typescript-log-verbosity "debug"
      lsp-clients-typescript-plugins 
        (vector
          (list :name "@vsintellicode/typescript-intellicode-plugin"
                :location "<home>/.vscode/extensions/visualstudioexptteam.vscodeintellicode-1.1.9/")))
```

### Troubleshooting 
Check the logs (usually created in `<project-root>/.log/tsserver.log`.

### Plugins
- https://github.com/pandell/typescript-plugin-css-modules
- https://github.com/Microsoft/typescript-tslint-plugin
- https://marketplace.visualstudio.com/items?itemName=VisualStudioExptTeam.vscodeintellicode 
- https://github.com/Microsoft/typescript-styled-plugin
- https://github.com/Quramy/ts-graphql-plugin
