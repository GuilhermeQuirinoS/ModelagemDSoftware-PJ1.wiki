| UC05  | Renovação de Empréstimo
|-------------------------|--------------------------------------------|
| Atores                  | Bibliotcário e Aluno |
| Sumário                 | Aluno extende o prazo de devolução do livro        |
| Pré-Condições           | Aluino ter o livro emprestado |
| Pós-Condições           | Livro renovado por mais tempo |
***

### Fluxo Principal

```
1. Aluno solicita renovação do livro ao Bibliotecário
2. Bibliotecário realiza login no sistema
3. Senha [FS01]
4. Seleciona "Renovação de empréstimo"
5. Sistema solicita RA do aluno [FS02]
6. Seleciona o livro que gostaria de renovar
7. Livro renovado [FS03]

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
1. R.A inválido
2. Sistema solicita R.A novamente
```

### [FS03]

```
1. Erro ao renovar o livro
2. Retorna ao passo 4 do Fluxo Principal
```


