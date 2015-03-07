You can add external compilers into the Badger command line tool by creating a JSON file in `${HOME}/.badger/compilers` named `my-compiler.json` with the following content:

```json
{
  "command": "path/to/compiler",
  "ast": true
}
```

`command`: Specifies what to invoke for the external compiler. You can add options add the beginning as well if you want to.
`ast`: Specifies if you want to receive an AST file or the raw input source.

To invoke your external compiler from the tool:

```bash
badger -c my-compiler hello.badger
```

If you specify compiler options like this:

```bash
badger -c my-compiler -Opretty -Osomekey=somevalue hello.badger
```

they will be passed to the external compiler:

```bash
path/to/compiler -Opretty -Osomekey=somevalue hello.badger
```
