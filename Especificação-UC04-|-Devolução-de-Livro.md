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
5. Sistema solicita R.A do aluno [FS-02]
6. Sistema mostra livros a serem devolvidos pelo aluno
7. Bibliotecária seleciona livro devolvido dentro do sistema
8. Analisa se há pendências de devolução existentes (multas)
9. Bibliotecário confirma devolução no sistema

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
1. R.A não cadastrado
2. Sistema retorna para página principal
3. Bibliotecário vai para "Cadastrar usuário" UC-01
```


