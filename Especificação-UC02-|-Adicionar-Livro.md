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
3. Selecionar "Cadastrar Usuário"
4. Sitema solicita R.A do aluno [FS02]
5. Sistema solicita senha do aluno [FS03]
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
1. Erro ao realizar cadastro
2. Retorna para o passo 3 do Fluxo Principal
```

