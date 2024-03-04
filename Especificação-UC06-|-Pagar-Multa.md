| UC06  | Pagar Multa
|-------------------------|--------------------------------------------|
| Atores                  | Bibliotcário e Aluno |
| Sumário                 |  Aluno efetua o pagamento de multas pendentes na biblioteca. As multas podem ser decorrentes de atrasos na devolução de materiais ou outras infrações         |
| Pré-Condições           | Existe uma multa pendente associada ao Aluno. |
| Pós-Condições           | O Aluno recebe um comprovante de pagamento|
***

### Fluxo Principal

```
1. Aluno acessa o sistema da biblioteca.
2. Sistema exibe a opção de pagamento de multa [FS01]
3. Aluno seleciona a opção de pagamento.
4. Sistema gera o boleto para pagamento da multa
5. Aluno realiza pagamento da multa [FS02]
6. Sistema registra o pagamento e atualiza o status da multa.

```

***
## Fluxo Alternativo

### [FS01]

```
1. Se não houver multa pendente para o usuário, o sistema exibe uma mensagem informando que não há multas a serem pagas.
2. O caso de uso é encerrado.
```

### [FS02]

```
1. Se o usuário inserir um valor incorreto para pagamento, o sistema exibe uma mensagem de erro.
2. O usuário deve corrigir o valor e tentar novamente.
```

