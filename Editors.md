# Sublime Text
Using package control, install the [Typescript package](https://packagecontrol.io/packages/TypeScript).

This allows Sublime to provide language services for Sublime!

![Showing description](https://i.imgur.com/ZdHiEsP.png)

## Sublime Build
A Sublime build file can also be used to speed up your workflow.
```js
{
	"cmd": "tstl -p $folder --outDir lua --luaLibImport none && start cmd /c lovec $folder\\lua",
	"shell": true
}
```

# VS Code
Visual Studio Code's Typescript features remain more updated than Sublime's.

![Showing description in VS Code](https://i.imgur.com/73FIIes.png)