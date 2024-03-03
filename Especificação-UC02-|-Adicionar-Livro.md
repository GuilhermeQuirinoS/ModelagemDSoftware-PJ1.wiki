| UC02  | - Adicionar Livro
|-------------------------|--------------------------------------------|
| Atores                  | Bibliotcário |
| Sumário                 | Adiciona livros ao acervo da biblioteca          |
| Pré-Condições           | Ter alguma(s) unicdades de livros à serem adicionados |
| Pós-Condições           | Livro disponível para empréstimo |
***

### Fluxo Principal

```
1. Login
2. Senha [FS01]
3. Selecionar "Adicionar Livro"
4. Sitema solicita atributos do livro (nome, autor, gênero e quantidade)
5. Sistema finaliza adição do livro [FS02]
```

***
## Fluxo Alternativo

### [FS01]

```
1. Senha digitada é invalida 
2. Sistema solicita a senha novamente
```

### [FS02]

```
1. Erro ao adicionar o livro
2. Retorna ao passo 3 do Fluxo Principal
```


