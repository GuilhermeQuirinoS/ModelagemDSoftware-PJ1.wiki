| UC04  | Consultar Acervo
|-------------------------|--------------------------------------------|
| Atores                  | Bibliotcário e Aluno |
| Sumário                 | Consultar Acervo        |
| Pré-Condições           | Aluno ou Bibliotecário precisam estar logados no sistema |
| Pós-Condições           | Sistema mostra as informações do livro pesquisado|
***

### Fluxo Principal

```
1. Aluno ou Bibliotecário realizam login no sistema da biblioteca
2. Aluno ou Bibliotecário acessam o acervo de livros
3. Aluno ou Bibliotecário realizam pesquisam no acervo [FS01]
4. Sistema retorna o livro da pesquisa realizada [FS02/FS03]


```

***
## Fluxo Alternativo

### [FS01]

```
1. Aluno ou Bibliotecário realizam pesquisa com nome errado
2. Sistema retorna que o livro não existe
3. Aluno ou Bibliotecário retorna ao passo 2 do Fluxo Principal
```

### [FS02]

```
1. Sistema realizou o empréstimo de toddas as cópias do livro
2. Sistema retorna a falta de cópias
3. Não tem como realizar um empréstimo do livro até que este seja devolvido no acervo
```

### [FS03]

```
1. O livro não existe no acervo
2. Sistema retorna a falta de cópias
3. Não tem como realizar um empréstimo do livro até que este seja adicionado no acervo
```


