| UC03  | Empréstimo de livro
|-------------------------|--------------------------------------------|
| Atores                  | Bibliotcário e aluno |
| Sumário                 | Realiza empréstimo de livro para o aluno         |
| Pré-Condições           | Livro disponível para empréstimo |
| Pós-Condições           | Livro em posse do aluno por um período de tempo |
***

### Fluxo Principal

```
1. Aluno consulta acervo [FS-06]
2. Aluno solicita empréstimo
3. Bibliotecário realiza login
4. Senha [FS-01]
5. Seleciona Empréstimo
6. Sistema solicita nome e autor do livro
7. Sistema solicita RA e senha do aluno [FS01/FS04]
8. Sistema confirma empréstimo
9. Sistema mostra data de devolução do livro [FS05]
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
### [FS04]

```
1. R.A informado não corresponde com aluno
2. Bibliotecário retorna a pagina e solicita novamente
3. R.A e carteirinha do aluno para confirmação de R.A
```
### [FS05]

```
1. Erro de confirmação
2. Sistema retorna ao passo 1 do Fluxo Principal
```
### [FS06]

```
1. Acervo não disponível/não existente
2. Retorna para pesquisa após apresentar erro
```