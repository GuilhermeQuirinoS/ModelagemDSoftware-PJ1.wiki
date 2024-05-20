| UC02  | Solicitar |
|-------------------|--------------------------------------------|
| **Atores**        | Servidor                                   |
| **Sumário**       | Permite a solicitação ao servidor de conteúdo            |
| **Pré-Condições** | NULL                                       |
| **Pós-Condições** | NULL                                       |

# Fluxo Principal

## 1. Receber requisição de conteúdo
- O sistema recebe uma solicitação de conteúdo.

## 2. Converter URL para IP via servidor DNS
- O sistema converte a URL fornecida para um endereço IP utilizando um servidor DNS.

## 3. Buscar o conteúdo solicitado (F001, F002, F003)
- O sistema busca o conteúdo solicitado com base no protocolo correspondente.

## 4. Retornar o conteúdo solicitado como resposta (F004)
- O sistema retorna o conteúdo solicitado ao usuário.

# Fluxos Alternativos

## (F001) Fluxo Alternativo - Busca HTTP

### 1. Carregar arquivos HTTP
- O sistema carrega os arquivos HTTP solicitados.

### 2. Retornar ao passo 3 do fluxo principal
- O fluxo retorna ao passo 3 do fluxo principal para continuar o processo.

## (F002) Fluxo Alternativo - Busca FTP

### 1. Carregar documentos FTP
- O sistema carrega os documentos solicitados via FTP.

### 2. Retornar ao passo 3 do fluxo principal
- O fluxo retorna ao passo 3 do fluxo principal para continuar o processo.

## (F003) Fluxo Alternativo - Busca SMTP

### 1. Carregar conteúdo dos emails
- O sistema carrega o conteúdo dos emails solicitados via SMTP.

### 2. Retornar ao passo 3 do fluxo principal
- O fluxo retorna ao passo 3 do fluxo principal para continuar o processo.

## (F004) Fluxo Alternativo - Conteúdo Não Encontrado

### 1. Conteúdo não encontrado
- O sistema não encontra o conteúdo solicitado.

### 2. Retornar erro como resposta
- O sistema retorna um erro informando que o conteúdo não foi encontrado.

---

Essa formatação segue o estilo solicitado e é adequada para inclusão em uma Wiki do GitHub ou outro documento similar.