Badger can be compiled to an AST structure that is encoded in JSON. This allows multiple languages to very easily interpret Badger programs.

## Hello World

```badger
print("Hello World")
```

```json
{
  "declarations": [],
  "statements": [
    {
      "type": "method call",
      "reference": "print",
      "args": [
        {
          "type": "string literal",
          "components": [
            "H",
            "e",
            "l",
            "l",
            "o",
            " ",
            "W",
            "o",
            "r",
            "l",
            "d"
          ]
        }
      ]
    }
  ]
}
```