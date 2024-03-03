| UC04  | Devolução de Livro
|-------------------------|--------------------------------------------|
| Atores                  | Bibliotcário e Aluno |
| Sumário                 | Devolve o livro emprestado ao acervo da bblioteca         |
| Pré-Condições           | Ter livro para retornar à biblioteca |
| Pós-Condições           | Livro devolvido ao acervo da biblioteca|
***

### Fluxo Principal

```
1. Aluno devolve Livro para Bibliotecária
2. Login
3. Senha [FS01]
4. Seleciona "Devolução de livro"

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


