# GBTP Project — Guia de Execução

## 📌 Sobre o Projeto

Este projeto implementa uma aplicação cliente-servidor utilizando o protocolo **GBTP (Gabio Bank Transaction Protocol)**.

O sistema é dividido em duas partes:

```txt
gabio-client  → Frontend (HTML + TypeScript)
gabio-server  → Backend (Node.js + TypeScript)
```

A comunicação entre cliente e servidor acontece utilizando **WebSocket**.

---

## 👤 Componentes

Os seguintes membros fizeram parte do desenvolvimento dessa aplicação:

- Deyvison Samuel Gomes do Nascimento
- Paulo Henrique Sales Lima

---

# 📋 Pré-requisitos

Antes de iniciar, é necessário ter instalado:

- Node.js
- npm

Para verificar se estão instalados:

```bash
node -v
npm -v
```

---

# 📂 Estrutura do Projeto

```txt
GBTP_project-main/
│
├── gabio-client
├── gabio-server
├── README.md
└── package.json
```

---

# 🚀 Executando o Backend (Servidor)

## 1. Entrar na pasta do servidor

```bash
cd gabio-server
```

## 2. Instalar as dependências

```bash
npm install
```

## 3. Compilar o TypeScript

```bash
npm run build
```

Este comando irá gerar a pasta:

```txt
dist/
```

## 4. Iniciar o servidor

```bash
npm start
```

Se tudo estiver correto, aparecerá:

```txt
Servidor WebSocket rodando na porta 8080
```

O backend ficará disponível em:

```txt
ws://localhost:8080
```

---

# 🌐 Executando o Frontend (Cliente)

> Abra um NOVO terminal sem fechar o backend.

## 1. Entrar na pasta do cliente

```bash
cd gabio-client
```

## 2. Instalar as dependências

```bash
npm install
```

## 3. Iniciar o frontend

```bash
npm start
```

O Parcel iniciará o servidor local.

Provavelmente aparecerá algo semelhante a:

```txt
Server running at http://localhost:1234
```

## 4. Abrir no navegador

Abra:

```txt
http://localhost:1234
```

---

# 🔄 Funcionamento da Aplicação

O frontend envia mensagens no formato GBTP para o servidor.

Exemplo de mensagem enviada:

```txt
OPERATION:DEPOSIT
ACCOUNT_ID:1001
TO_ACCOUNT_ID:
VALUE:100
```

O servidor processa a operação e retorna:

```txt
STATUS:OK
MESSAGE:Depósito realizado com sucesso
BALANCE:600.00
```

---

# 🏦 Contas Iniciais do Sistema

O servidor inicia com as seguintes contas fictícias:

| Conta | Saldo Inicial |
|---|---|
| 1001 | 500.00 |
| 1002 | 300.00 |
| 1003 | 700.00 |

---

# 📌 Operações Disponíveis

## BALANCE

Consulta o saldo da conta.

### Exemplo

```txt
OPERATION:BALANCE
ACCOUNT_ID:1001
TO_ACCOUNT_ID:
VALUE:0
```

## DEPOSIT

Realiza depósito em uma conta.

### Exemplo

```txt
OPERATION:DEPOSIT
ACCOUNT_ID:1001
TO_ACCOUNT_ID:
VALUE:100
```

## WITHDRAW

Realiza saque da conta.

### Exemplo

```txt
OPERATION:WITHDRAW
ACCOUNT_ID:1001
TO_ACCOUNT_ID:
VALUE:50
```

## TRANSFER

Realiza transferência entre contas.

### Exemplo

```txt
OPERATION:TRANSFER
ACCOUNT_ID:1001
TO_ACCOUNT_ID:1002
VALUE:75
```

---

