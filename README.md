# KZA syntax

TextMate grammar for [KZA](https://github.com/sadykbekAzamat/kza), an open-source programming
language with Kazakh syntax. Files with the `.kza` extension.

- Grammar: [`grammars/kza.tmLanguage.json`](grammars/kza.tmLanguage.json), scope `source.kza`
- Samples: [`samples/`](samples): real programs written in current KZA (classes, higher-order
  functions, loops, lists, text processing, a window with widgets and anonymous functions, JSON from the internet, a
  desktop app with its own title bar, settings and a «Save» dialog, and a stopwatch with a timer and a modal window)

The grammar highlights keywords, declarations, functions and methods, classes, typed lists
(`тізім<бүтін>`), function types (`функция(бүтін): бүтін`), anonymous functions, modules
(`жүкте "есеп.kza" ретінде есеп;`, `жаңа есеп.Санауыш()`), built-in functions (drawing,
windows, networking, files, dialogs, the clipboard, the camera and sound too), strings with escapes, numbers, comments and operators. Kazakh (Cyrillic) identifiers work, because word boundaries use the
Unicode properties `\p{L}` and `\p{N}`.

## Where it is used

- The [KZA Language extension for VS Code](https://marketplace.visualstudio.com/items?itemName=kz-beta.kza-language)
- Intended for [GitHub Linguist](https://github.com/github-linguist/linguist), so that GitHub
  can recognize and highlight `.kza` files

## Contributing

The grammar is developed together with the language, in
[`editors/vscode/syntaxes`](https://github.com/sadykbekAzamat/kza/tree/main/editors/vscode/syntaxes)
of the KZA repository; this repository publishes a copy. Please open issues and pull requests
there.

## License

[MIT](LICENSE). The samples are covered by the same license.
