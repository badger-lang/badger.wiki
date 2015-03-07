Badger can be compiled to an AST structure that is encoded in JSON. This allows multiple languages to very easily interpret Badger programs.

The AST looks very very big compared to the input. This is a good thing, because it allows people to write simple compilers and interpreters of the AST.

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
            "Hello World"
          ]
        }
      ]
    }
  ]
}
```

## HTTP Example

```badger
print("DirectCode Repositories:")

let url = "https://api.github.com/users/DirectMyFile/repos?type=owner&sort=full_name&direction=asc"

let http = make(HttpClient)
let response = http.get(url)
let json = JSON.parse(response.body)

for repo in json {
  print("- " + repo.name)
}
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
            "DirectCode Repositories:"
          ]
        }
      ]
    },
    {
      "type": "assignment",
      "reference": "url",
      "value": {
        "type": "string literal",
        "components": [
          "https://api.github.com/users/DirectMyFile/repos?type=owner&sort=full_name&direction=asc"
        ]
      },
      "immutable": true,
      "isInitialDefine": true
    },
    {
      "type": "assignment",
      "reference": "http",
      "value": {
        "type": "method call",
        "reference": "make",
        "args": [
          {
            "type": "variable reference",
            "identifier": "HttpClient"
          }
        ]
      },
      "immutable": true,
      "isInitialDefine": true
    },
    {
      "type": "assignment",
      "reference": "response",
      "value": {
        "type": "method call",
        "reference": {
          "type": "access",
          "reference": {
            "type": "variable reference",
            "identifier": "http"
          },
          "identifier": "get"
        },
        "args": [
          {
            "type": "variable reference",
            "identifier": "url"
          }
        ]
      },
      "immutable": true,
      "isInitialDefine": true
    },
    {
      "type": "assignment",
      "reference": "json",
      "value": {
        "type": "method call",
        "reference": {
          "type": "access",
          "reference": {
            "type": "variable reference",
            "identifier": "JSON"
          },
          "identifier": "parse"
        },
        "args": [
          {
            "type": "access",
            "reference": {
              "type": "variable reference",
              "identifier": "response"
            },
            "identifier": "body"
          }
        ]
      },
      "immutable": true,
      "isInitialDefine": true
    },
    {
      "type": "for in",
      "identifier": "repo",
      "value": {
        "type": "variable reference",
        "identifier": "json"
      },
      "block": [
        {
          "type": "method call",
          "reference": "print",
          "args": [
            {
              "type": "operator",
              "left": {
                "type": "string literal",
                "components": [
                  "- "
                ]
              },
              "right": {
                "type": "access",
                "reference": {
                  "type": "variable reference",
                  "identifier": "repo"
                },
                "identifier": "name"
              },
              "op": "+"
            }
          ]
        }
      ]
    }
  ]
}
```