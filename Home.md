## less wiki

### Compilar: 
```

lessc input.less output.css

```



***


### Variável: 
`@cor-padrao: blue;`

`.header {`
  `background: fade(@cor-padrao, 80); border-top: 5px solid @cor-padrao;`
`}`

`.destaque button {`
  `background: @cor-padrao;`
`}`


***


### Funções de cor 
fade:
`.header {`
  `background: fade(@cor-padrao, 80); border-top: 5px solid @cor-padrao;`
`}`

lightnen:
`.destaque button:hover {`
  `background: lighten(@cor-padrao, 10)`
`}`

[http://lesscss.org/functions/#color-channel](http://lesscss.org/functions/#color-channel)

