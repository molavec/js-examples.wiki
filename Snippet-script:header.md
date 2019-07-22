Es posible añadir un snippet en Visual Studio para facilitar el insertar texto en el encabezado. 

[Para saber más acerca de snippets definidos por el usuario en Visual Studio visita este enlace](https://code.visualstudio.com/docs/editor/userdefinedsnippets)

![script:header snippet](http://www.clipular.com/c/5505210129317888.png?k=An0f6V83SKWlYVmXQA0JfgiVuJE)

Desde el selector de opciones de Visual Studio (Cmd + Shift + P ) escribe:

**Preferences: Configure User Snippet**

y luego 

**New Global Snippet File...**

```json
{
  "script header": {
    "scope": "javascript,typescript,java",
    "prefix": "script:header",
    "body": [
      "/**",
      "* ${1: filename}: ${2: title}",
      "*",
      "* Description:",
      "* ${3: description}",
      "*",
      "* How execute:",
      "* $ node scope/${1: filename}.js",
      "* $ node yarn:${1: filename}",
      "*",
      "*/"
      ],
    "description": "Comentario que explica detalles del script y como ejecutarlo."
  }
}
```

