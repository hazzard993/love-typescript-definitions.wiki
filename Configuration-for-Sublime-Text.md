The following code can be used for a Sublime Build.
```js
{
	"cmd": "tstl -p $folder --outDir lua --luaLibImport none && start cmd /c lovec $folder\\lua",
	"shell": true
}
```
The [Sublime Typescript Plugin](https://github.com/Microsoft/TypeScript-Sublime-Plugin) works great for the editor.