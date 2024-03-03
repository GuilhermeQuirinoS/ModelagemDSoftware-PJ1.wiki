| UC01  | - Realiza Cadastro
|-------------------------|--------------------------------------------|
| Atores                  | Usuário Master, Usuário Controlador e Passageiro VIP |
| Sumário                 | Realizar o cadastro no Sistema            |
| Pré-Condições           | Usuário Controlador e Passageiro VIP deverão entrar em contato com o Usuário Master |
| Pós-Condições           | Sistema armazena os dados do Usuário Controlador e Passageiro VIP e libera os devidos acessos |
| Ponto de Inclusão       | Não há nenhum Ponto de Inclusão           |
| Ponto de Extensão       | Não há nenhum Ponto de Extensão           |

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

